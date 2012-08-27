Screenshots and Comparing to Masters
===
Taking snapshots in webdriver is simple.

```
Page.browser.screenshot.save filename
```

This is great for debug and we're trying to get this functionality into all of our test html output. That said, there are times where we want to compare the output with a known-good master copy to make sure that nothing has changed. The Watirmark::Screenshot module was designed to handle this case. 

```
require 'watirmark/screenshot'
screenshot = Watirmark::Screenshot.take
master_snapshot = Watirmark::Screenshot::Master.new(master, screenshot)
screenshot.md5.should == master_snapshot.md5
```

A new configuration option 'create_master_snapshots=true' will allow you to generate new masters from the current snapshots (just be sure to visually inspect the images and make sure they are what you expect)

RSpec Usage
---
(1) Add a shared_examples method to your runner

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

(2) In your spec files you can add the test case, comparing the current screen contents with a master screenshot

```    
it_behaves_like "screenshot" do
  let(:master) {File.dirname(__FILE__) + "/masters/some-descriptive-filename.png"}
end
```



Cucumber Usage
---
TBD




