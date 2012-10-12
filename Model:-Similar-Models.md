The Similar Models feature helps the controller determine what the model and supermodel should be set to when it is passed another model. 
For example: 
```
          Car
         /   \
    Volvo      Lexus
```
Car, Volvo, and Lexus are all models.
To set a similar model for a model, use `model_type ModelName` within the model factory.

The following is the code version of the above diagram.
```ruby
Car = Watirmark::Model.factory do
  keywords *CarControllerView.keywords
end

Volvo = Watirmark::Model.factory do
  keywords *CarControllerView.keywords
  model_type Car
end

Lexus = Watirmark::Model.factory do
  keywords *CarControllerView.keywords
  model_type Car
end

class CarController < Watirmark::WebPage::Controller
  @model = Car
  @view = CarControllerView
end

@controller = CarController.new(Volvo.new)
@controller2 = CarController.new(Lexus.new)
```
When the first `@controller` is created, a new Volvo model is passed into it. The `@supermodel` of the controller will now be set to Volvo. The controller then checks if Volvo is a type of Car. A Volvo is a type of car, so it will set the controller's `@model` to a Volvo. 

This feature is helpful because a controller then will know whether it can handle a certain model or not. If the model that is passed in is a similar model, then the controller should know exactly how to handle the passed in model. 