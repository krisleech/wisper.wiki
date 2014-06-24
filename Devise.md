Use `build_resource` to get access to the user model and subscribe a listener.

```ruby
class RegistrationsController < Devise::RegistrationsController
  def build_resource(sign_up_params)                                                       
    super.subscribe(RegistrationMailer.new)                                                 
  end
end
```

```ruby
class User < ActiveRecord::Base
  include Wisper::Publisher

  after_create do
    publish(:user_created, self)
  end
end
```

Another option is to [globally subscribe](https://github.com/krisleech/wisper#global-listeners) a listener meaning you don't need to create a custom devise controller like in the above example.