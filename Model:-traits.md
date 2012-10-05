There are times where you'd like to be able to share sets of defaults across models. You can accomplish this by packaging defaults into 'traits' which can be reused across model definitions. 

```ruby
module Watirmark::Model
  trait :some_trait_name do
    default.keyword_name {value}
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
    default.billing_street {"555 Main St"}
    default.billing_city   {"Austin"}
    default.billing_state  {"TX"}
    default.billing_zip    {"78758"}
  end

  trait :credit_card do
    default.cardnumber {4111111111111111}
  end
end

module UserDonations
  DonorModel = Watirmark::Model::Base.new(*DonorView.keywords) do
    default.first_name {"first_#{uuid}"}
    default.last_name {"last_#{uuid}"}
    traits :billing_address, :credit_card
  end

  TeamRaiserDonorModel = Watirmark::Model::Base.new(*TeamRaiserDonorView.keywords) do
    default.first_name     {"first_#{uuid}"}
    default.last_name      {"last_#{uuid}"}
    default.reg_user_name  {"user_#{uuid}"}
    default.reg_password   {"password"}
    traits :billing_address, :credit_card
  end
end
```

