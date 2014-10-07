Wisper currently has support for Sidekiq, Celluloid and ActiveJob.

The process for each is similar, here Sidekiq is used as an example:

## Gemfile

```ruby
gem 'wisper-sidekiq'
```

## Subscribing

```ruby
publisher.subscribe(MyListener, async: true)
```

Note that when publishing async that the listener must be a class. This is a limitation of the background queues. Note: This is not a limiation of Celluloid.

# Publishing

```ruby
publish(:user_created, user.id)
```

The arguments broadcast must be simple seralizable objects such as string and integer. Except in the case of ActiveJob and ActiveRecord models thanks to GlobalID.

# Troubleshooting and Tips

If you have problems first check that the background queue is set up correctly, can you create a job on the queue without using wisper?

Are exceptions occuring in the job? Try setting `async: false` and re-running the code.

Are you expecting async to work in your tests some queues may run jobs synchronously in test environments.

Ensure your jobs are [Idempotent](http://www.sitepoint.com/dont-get-activejob/).

If you are still having problems please ask a question on StackOverflow.