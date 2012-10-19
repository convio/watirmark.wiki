Factory is another way of creating a model class within Watirmark. It does the same thing that `Watirmark::Model::Base.new` does, which creates a Model Class, but it formats it in a way that makes it easier to comprehend while reading the code.

An example of how factory works:
```ruby
SingleDonorModel  = Watirmark::Model.factory do        
    keywords *SingleDonorModelView.keywords
    traits :donor_address
    model_type Donor         
    defaults do
        first_name {"John"}
        last_name  {"Smith"}
    end
end
```
This factory will create a class SingleDonorModel  . 

The keywords are now in the format `keywords :keyword, ...` instead of putting them in the initialize parameter, `Watirmark::Model::Base.new(:keyword, ...)`

The defaults are now another block within the factory as shown. Calling default.keyword is no longer needed.