```ruby
class MyController < ApplicationController
  def create
    @service = MyService.new(...)

    @service.on(:successful) { redirect_to ... }
    @service.on(:failed)     { render ... }

    @service.run
  end
end
```