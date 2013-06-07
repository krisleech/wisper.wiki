This shows how to mimick the behaviour of `ActiveRecord::Observer` callbacks.

```ruby
class Bid < ActiveRecord::Base
  include Wisper::Publisher

  validates :amount, :presence => true

  after_create do
    broadcast(:after_create, self)
  end
end

class BidObserver
  def after_create(bid)
    # ...
  end
end

class BidsController
  def new
    @bid = Bid.new
  end

  def create
    @bid = Bid.new(:amount => 40)
    @bid.subscribe(BidObserver.new)
    @bid.save
  end
end
```