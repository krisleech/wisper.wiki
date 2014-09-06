This example uses callbacks to publish both creation successful and creation failed events.

## Model

```ruby
class Bid < ActiveRecord::Base
  include Wisper::Publisher

  after_create     :publish_creation_successful
  after_validation :publish_creation_failed, on: :create

  private

  def publish_creation_successful
    broadcast(:bid_creation_successful, self)
  end

  def publish_creation_failed
    broadcast(:bid_creation_failed, self) if errors.any?
  end
end
```

## Controller

```ruby
class BidsController < ApplicationController
  def create
    @bid = Bid.new(bid_params)
    @bid.subscribe(BidListener.new)
    @bid.on(:bid_creation_successful) { |bid| redirect_to bids_path }
    @bid.on(:bid_creation_failed)     { |bid| render action: 'new'  }
    @bid.save
  end
end