This feature allows the tester to create traits for models that can then be shared across models.

```ruby
module Watirmark::Model
  trait :baker_family do
    default.middle_name {"#{uuid}"}
    default.last_name   {"Baker"}
  end

  trait :baker_credit_card do
    default.cardnumber {4111111111111111}
  end
end
```
Here, the traits :baker_family and :baker_credit_card are created and have the default values created. These values can then be used in the creation of models by calling `traits` followed by the trait names

```ruby
@model_a = Watirmark::Model::Base.new(:first_name, :last_name, :middle_name, :cardnumber) do
  default.first_name {"Joe"}
  traits :baker_family, :baker_credit_card
end

@model_b = Watirmark::Model::Base.new(:first_name, :last_name, :middle_name, :cardnumber) do
  default.first_name {"Jane"}
  traits :baker_family, :baker_credit_card
end
```

@model_a will now have the first name Joe and have the last name Baker with its uuid as its middle name. @model_b will also have the same last name, Baker, and its uuid as its middle name, but will have a different first name Jane.

This feature will clean up some code that have similar traits.
