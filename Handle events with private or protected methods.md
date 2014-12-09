Wisper only allows listeners public methods to handle events. In some cases you might have a listener and would prefer the event handlers to be private methods. This might be the case is an object is both a publisher and listener. For a discussion around this please see [this issue](https://github.com/krisleech/wisper/issues/75).

To allow protected and private methods to handle events a small hack is needed.

```ruby
class ExposePrivateMethods
  def initialize(target)
    @target = target
  end

  def method_missing(method, *args, &block)
    if @target.respond_to?(method, include_all: true)
      @target.send(method, *args)
    else
      super
    end
  end

  def respond_to?(method)
    @target.respond_to?(method, include_all: true) || super
  end
end
```

Add a constructor method to the listener class to return a pre-wrapped listener, such as:

```ruby
class MyListener
 def self.new_with_callbacks(*args)
   new(*args).with_callbacks
 end

  def with_callbacks
    ExposePrivateMethods.new(self)
  end
end
```

and subscribe:

```ruby
my_publisher.subscribe(MyListener.new_with_callbacks)
```

A fuller example would be a service object which needs to call another service object and listen for its events.

```ruby
class MyService
  def call
    # ...
    other_service = OtherService.new

    other_service.subscribe(self.with_callbacks)  
  end

  private

  # private, but is made publicly accessible by ExposePrivateMethods wrapper
  def on_other_service_successful
    # ...
  end

  def with_callbacks
    ExposePrivateMethods.new(self)
  end
end
```