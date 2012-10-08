Factory is another way of creating a model class within Watirmark. It does the same thing that `Watirmark::Model::Base.new` does, which creates a Model Class, but it formats it in a way that makes it easier to comprehend while reading the code.

An example of how factory works:
```ruby
module Watirmark::Model
    factory(:Container) do        
        keywords :name, :value, :text
        traits :some_trait
        model :SomeModel          
        defaults do
            name {"A"}
            value {4}
            text {"HELLO WORLD"}
        end
    end
end
```
This factory will create a class Container within Watirmark::Model. In order to access the class with the tests, use Watirmark::Model::Container. 

The keywords are now in the format `keywords :keyword, ...` instead of putting them in the initialize parameter, `Watirmark::Model::Base.new(:keyword, ...)`

The defaults are now another block within the factory as shown. Calling default.keyword is no longer needed.
