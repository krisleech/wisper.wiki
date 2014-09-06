This shows an example of how you can move success/failure responses (e.g. sending email) out of a command in to a separate object (the subscriber). This allows testing of the command without having to mock/stub the sending of email.

```ruby
class CreateFolders
  include Wisper::Publisher
  attr_reader :entry

  def initialize(entry)
    @entry = entry
  end

  def execute
    # ...
    broadcast(:successful, entry)
  end
end
```

```ruby
class AfterCreateFolder
  def successful(entry)
    # ...
  end 
end
```

```ruby
command = CreateFolder.new(entry)
command.subscribe(AfterCreateFolder.new)
command.execute
```

## broadcast conditional

Here are some other patterns for the conditionally broadcasting you might want to consider:

### broadcast based on exceptions

```ruby
def execute
  # ...
rescue exception
  broadcast(:failed, exception)
else
  broadcast(:successful)
end
```

### broadcast based on validity

```ruby
def execute(form)
  if form.valid?
    new_order = Order.create(form.attributes)
    broadcast(:successful, new_order)
  else
    broadcast(:failed, form)
  end
end
```

`form` would be something like:

```ruby
class OrderForm
  include ActiveModel
  include Virtus

  attribute :customer
  attribute :quantity
  attribute :deliver_at

  validates :customer, :presence => true, :strict => true
  validates :quantity, :deliver_at, :presence => true
end
```