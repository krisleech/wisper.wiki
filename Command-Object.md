This show an example of how you can move success/failure responses (e.g. sending email)  out of a command in to a seperate object (the subscriber). This allows testing of the command without having to mock/stub the sending of email.

```ruby
class CreateFolders
  include Wisper::Publisher
  attr_reader :entry

  def initalize(entry)
    @entry = entry
  end

  def execute
    # ...
    broadcast(:successful, self)
  rescue StandardError => exception
    broadcast(:failed, self, exception)
  end
end
```

```ruby
class AfterCreateFolder
  def successful(command)
    # ...
  end
 
  def failed(command, exception)
    # ...
  end
end
```

```ruby
command = CreateFolder.new(entry)
command.subscribe(AfterCreateFolder.new)
command.execute
```