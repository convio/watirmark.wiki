The controller has a built-in set of hooks that will fire if you define the method in your controller. These are extremely useful for cases where the behavior of an html element deviates from the general case. 

# KEYWORD_value
This is great for cases where you want to normalize the string so the value is always formatted properly. (Note that this can cause issues when you want to force a failure when inputs are not well-formed)

```ruby
  # for the keyword :currency
  def currency_value
    "$#{@model.currency}"
  end
```

# before_KEYWORD
Executes an action before a keyword is populated

```ruby
  # for the keyword :profile_image
  def before_profile_image
    @view.image.fire_event('OnChange')
  end
```
# after_KEYWORD
Executes an action after a keyword is populated

```ruby
  # for the keyword :profile_image
  def after_profile_image
    @view.upload_button.click
  end
```

# populate_KEYWORD
Overrides the population of a given keyword

```ruby
  # for the keyword :teamdivisions
  def populate_teamdivisions
    @model.teamdivisions.each do |team|
      @view.teamdivision.set team
    end
  end
```

# verify_KEYWORD 
Overrides the verificationof a given keyword

```ruby
  # for the keyword :image
  def verify_image
    if @view.uploadimage.exists?
      assert @model.image == 'nil'
    elsif @view.uploaddifferentimage.exists?
      assert @model.image != 'nil'
    end
  end
```

