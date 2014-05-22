```ruby
class MyController < ApplicationController
  def create
    @service = MyService.new(...)

    # subscribe...
 
    @service.run

    @service.on(:successful) { redirect_to ... }
    @service.on(:failed)     { render ... }
  end
end
```