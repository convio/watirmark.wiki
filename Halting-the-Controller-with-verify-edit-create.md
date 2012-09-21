This feature allows the tester to stop the controller during verify, edit, or create when a block of code inputted returns true. 

For example: 
```
c = DonationUser.new(
  :lastname => "LOGINTEST1",
  :creditcard => "Visa",
  :zip => 78732
  ...
)
...
c.verify_until {  DonationUserBillingView.zip.present?  }
c.edit_until   {  DonationUserBillingView.zip.present?  }
c.create_until {  DonationUserBillingView.zip.present?  }
...
```

When the block, `DonationUserBillingView.zip.present?` evaluates to true, the controller will not populate_data or verify_data and will stay on the page.

The feature uses a checker that runs every time a button or link is clicked. This checker will `throw :stop_condition_met` once the block evaluates to true. `:stop_condition_met` is then caught, which allows the method verify/edit/create_until to stop and the tester can continue testing with the current page. 

If the block of code is either empty or never evaluates to true, then the method will raise  `Watirmark::TestError, "Expected a stop condition but no stop conditon met!"`

###verify_until  {  block  }
This runs through the action verify until the block evaluates to true
###edit_until  {  block  }
This runs through the action edit until the block evaluates to true
###create_until  {  block  }
This runs through the action create until the block evaluates to true