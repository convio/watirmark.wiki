There are times where you'd like to be able to share sets of defaults across models. You can accomplish this by packaging defaults into 'traits' which can be reused across model definitions. The traits themselves can also take traits.

```ruby
module Watirmark::Model
  trait :some_trait_name do
    defaults do
      keyword_name {value}
    end
    traits :nested_trait #This is only if you want to have nested traits
  end
end
```

These traits are global to the Watirmark::Model namespace so be careful that you're using names that are generic but won't collide. This can then be included in a model definition. 

```ruby
Model = Watirmark::Model::Base.new(*keywords) do
  traits :some_trait_name   # you can declare one or more traits here
end
```



Here's a more practical example of how traits could be used:

```ruby
module Watirmark::Model
  trait :billing_address do
    defaults do
      billing_street {"555 Main St"}
      billing_city   {"Austin"}
      billing_state  {"TX"}
      billing_zip    {"78758"}
    end
  end

  trait :credit_card do
    default.cardnumber {4111111111111111}
  end
end

module UserDonations
  DonorModel = Watirmark::Model::Base.new(*DonorView.keywords) do
    traits :billing_address, :credit_card
    defaults do
      first_name {"first_#{uuid}"}
      last_name {"last_#{uuid}"}
    end
  end

  TeamRaiserDonorModel = Watirmark::Model::Base.new(*TeamRaiserDonorView.keywords) do
    traits :billing_address, :credit_card
    defaults do
      first_name     {"first_#{uuid}"}
      last_name      {"last_#{uuid}"}
      reg_user_name  {"user_#{uuid}"}
      reg_password   {"password"}
    end
  end
end
```
