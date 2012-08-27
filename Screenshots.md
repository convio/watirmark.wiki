Screenshots and Comparing to Masters
===
There are a few places where we take screenshots and include them in the HTML output. This is simply:

```
Page.browser.screenshot.save filename
```

While this is great, there are times where we want to compare the output with a known-good master copy to make sure that nothing has changed. The Watirmark::Screenshot module was designed to handle this case. 

```
require 'watirmark/screenshot'
screenshot = Watirmark::Screenshot.take
master_snapshot = Watirmark::Screenshot::Master.new(master, screenshot)
screenshot.md5.should == master_snapshot.md5
```

A new configuration option 'create_master_snapshots' will generate new masters from your scripts if set to 'true'. This is useful when you have no existing masters and want to generate them first (just be sure to visually inspect the images to make sure they are what you expect)

RSpec Usage
---
First, add a shared_examples method to your runner:

```
RSpec.configure do |runner|
  runner.shared_examples "screenshot" do
    specify "compare with master" do
      raise "No master screenshot defined!" unless master
      screenshot = Watirmark::Screenshot.take
      master_snapshot = Watirmark::Screenshot::Master.new(master, screenshot)
      screenshot.md5.should == master_snapshot.md5
    end
  end

end
```

Then in your spec files, for any describe block, you can add the test to compare with a master

```    
it_behaves_like "screenshot" do
  let(:master) {File.dirname(__FILE__) + "/masters/some-descriptive-filename.png"}
end
```



Cucumber Usage
---
TBD




