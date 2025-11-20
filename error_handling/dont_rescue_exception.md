# Don't rescue Exception, rescue StandardError

**Source**: [rails-bestpractices.com](https://rails-bestpractices.com/posts/2012/11/01/dont-rescue-exception-rescue-standarderror/)

**Date**: November 1, 2012

**Author**: Richard Bradley

## Description

In C# or Java, you can `catch (Exception)` to rescue all exception types. However, in Ruby you should almost never catch `Exception`, but only catch `StandardError`.

## Why

- `Exception` includes system-level exceptions like `SystemExit`, `SignalException`, `NoMemoryError`
- These should typically not be caught as they indicate serious system problems
- `StandardError` is the base class for application-level exceptions
- Rescuing `Exception` can prevent proper system shutdown or error handling

## Bad Example

```ruby
# Bad - catches system-level exceptions
begin
  # some code
rescue Exception => e
  # This catches SystemExit, SignalException, etc.
  # Can prevent proper application shutdown
  logger.error(e)
end
```

## Good Example

```ruby
# Good - only catches application exceptions
begin
  # some code
rescue StandardError => e
  # Only catches application-level exceptions
  logger.error(e)
  # System exceptions are allowed to propagate
end

# Even better - be specific
begin
  # some code
rescue ActiveRecord::RecordNotFound => e
  # Handle specific exception type
  render_not_found
rescue ActiveRecord::RecordInvalid => e
  # Handle another specific type
  render_validation_errors(e.record)
end
```

## Related Practices

- Be specific with exception handling
- Let system exceptions propagate
- Log errors appropriately

## Tags

rescue, exception, error_handling, ruby

