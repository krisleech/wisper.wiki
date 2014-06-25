When using [Grape](https://github.com/intridea/grape) you need to explicitly use `body` within `on` blocks.

```ruby
post do
  rate_topic = RateTopic.new
  rate_topic.execute(rating)

  service.on(:success) do |rating|
    status(200)
    body { message: "Woo hoo!" }
  end

  service.on(:failure) do |errors|
   render_api_error!(errors, 400)
  end
end
```