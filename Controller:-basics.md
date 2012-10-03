Controllers are the main vehicle to drive the UI. You instantiate a controller and pass in a model. Then you call an action on the controller like #create or #edit. 

In the simplest case, you just need to wire the controller to a model and a view 

```ruby
class Contact < Watirmark::WebPage::Controller
  @model = ContactModel
  @view = ContactView
end
```

You can then exercise the UI, like creating a new ob

```ruby
Contact.new.create
```

In the simplest case, that's ALL you need. Most of the information needed to populate fields should be contained in your View.

# Actions
Actions are the commands you send to the controller. Watirmark bundles in some default actions for you and makes the assumption that you've handled the navigation in a well-formed way. 

Each action will call a method in the view of the same name and possible call populate_data or verify_data. for example, this is what the create method does:
'''ruby
def create
  @view.create @model
    populate_data
  end
end
'''

The #populate_data method goes through the keywords in the view and for every keyword that has a value set in the model, it will populate that value. The #verify_data method will verify the current value of the element on the web page matches what you provided in the model.

## create, edit, verify
The most common set of actions are #create, #edit, #verify and #delete. Each of these delegates to the view for navigation and then will complete the action as described above

## create, edit, verify with interrupt
There are times when you want to perform part of a CRUD operation and then stop. Please see this page for more details: [Controller: halting execution](https://github.com/convio/watirmark/wiki/Controller:--halting-execution-during-verify,-edit,-create)

## Other methods
The following methods will only delegate to the view: #delete, #copy, #restore, #archive, #activate, #deactivate, #publish, #unpublish

# Overriding default behavior
Many times, this will just work out of the box but in a lot of applications there are some elements that need special handling, such as firing a javascript event before populating or normalizing the input value. Below are the available methods you can use to modify the controller to accomplish these tasks.

## 
  # Override getting the keywords from the view and just use these keywords.
  # This is useful if there's a quickcreate or some path where the edit and
  # create screens are different
  keyword :keyword1, :keyword2, ...

  # When running the populate/verify methods, ignore these
  # keywords. Note that buttons and links won't get called
  # so you don't need to add them here, as they will just get ignored

  reject :keyword1, :keyword2, ...

  # Override how the controller populates.
  def populate_data
    super # to call the default populate
    # do something
  end

  # Override how the controller verifies.
  def verify_data
    super # to call the default verify
    # do something
  end

  # Change the model value for a keyword. Note that this
  # will both set the value using this and will verify
  # as if this is the model value so you shouldn't have to
  # override the verification unless they differ
  #
  # def #{keyword}_value; # do something; end

  def currency_value
    "$#{@model.currency}"
  end

  # Override verification for a given element.
  # In this example the file_field that sets the value is blank
  # when we verify so we just check that an image was uploaded
  # by looking at what buttons appear
  #
  # def verify_#{keyword}; # do something; end

  def verify_image
    if @view.uploadimage.exists?
      assert @model.image == 'nil'
    elsif @view.uploaddifferentimage.exists?
      assert @model.image != 'nil'
    end
  end


  # Override data population for a given element.
  # In this case we have a model value that maps
  # to a keyword that has no proc and we override
  # things here
  #
  # def populate_#{keyword}; # do something; end

  def populate_teamdivisions
    @model.teamdivisions.each do |team|
      @view.teamdivision.set team
      close_dialog_if_exists { @view.adddivbutton.click_no_wait }
      Watir::Waiter.wait_until do
        @view.divisionname(team).exists?
      end
    end
  end

  # Add behavior before an element is set (populate only)
  #
  # def before_#{keyword}; # do something; end

  def before_image
    @view.image.fire_event('OnChange')
  end

  # Add behavior after an element is set (populate only)
  #
  # def after_#{keyword}; # do something; end

  def after_image
    @view.upload_button.click
  end

  # Override the default submit behavior which is
  # to click a Save/Next/Finish button.
  def submit
    @view.completebutton.click
  end

  # Override the default submit behavior for a process page
  def process_page_[some_page_name]
    @view.completebutton.click
  end

  # Add behaviour before a process page is executed
  def before_process_page_[some_page_name]
    @view.somelink.click
  end

  ### METHODS FROM Watirmark::WebPage ###

  def create; end                  # navigates to the create page and runs populate_data
  def edit; end                    # navigates to the edit page and runs populate_data
  def verify; end                  # navigates to the edit page and runs verify_data
  def check_create_defaults; end   # navigates to the create page and runs verify_data

  ANY other methods should be created in the controller and delegated to the View:

  def delete; @view.delete; end
  def archive; @view.archive; end
  ...etc...

  # These methods will be called if defined.
  def before_all; end              # runs before any record is read.
  def before_each; end             # runs before each record (row/col)
  def after_each; end              # runs after each record (row/col)
  def after_all; end               # runs after all records processed

end
=end rdoc

