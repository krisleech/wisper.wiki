```ruby
class BidsController < ApplicationController
  def create
    @service = MyService.new(service_params)

    # subscribe...
 
    @service.run

    @service.on(:successful) { redirect_to ... }
    @service.on(:failed)     { render ... }
  end
end
```