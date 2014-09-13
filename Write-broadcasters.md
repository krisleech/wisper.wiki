# Writing a broadcaster adapter

THIS IS A WORK IN PROGRESS AND APPLIES TO MASTER BRANCH ONLY.

When an event is broadcast to a listener it is done so via an adapter which can choose how to broadcast that event. The default broadcaster simply does `listener.public_send(event_name, *args)`.

Broadcasters currently exist for [Celluloid](https://github.com/krisleech/wisper-celluloid).

- First create a new gem:

`bundle gem wisper-thingy_broadcaster`

- Add your broadcaster class which has a method `broadcast`.

```ruby
module Wisper
  module Thingy
    class ThingyBroadcaster  
      def broadcast(subscriber, publisher, event, *args)
        # ...
      end
    end
  end
end
```

That's it.