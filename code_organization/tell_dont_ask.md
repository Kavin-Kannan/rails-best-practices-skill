# Tell, don't ask

**Source**: [rails-bestpractices.com](https://rails-bestpractices.com/posts/2012/09/29/tell-dont-ask/)

**Date**: September 29, 2012

**Author**: Zamith

## Description

Methods should focus on what you want done and not how you want it.

## Why

- Reduces coupling between objects
- Encapsulates behavior within objects
- Makes code more maintainable
- Follows object-oriented principles

## Bad Example

```ruby
# Bad - asking about state and then acting
if user.active?
  user.send_notification
end

if order.total > 100
  order.apply_discount
end
```

## Good Example

```ruby
# Good - telling the object what to do
user.send_notification_if_active

order.apply_discount_if_eligible

# Or even better - encapsulate in the model
class User < ApplicationRecord
  def send_notification_if_active
    send_notification if active?
  end
end

class Order < ApplicationRecord
  def apply_discount_if_eligible
    apply_discount if total > 100
  end
end
```

## Related Practices

- Keep business logic in models
- Encapsulate behavior
- Reduce coupling

## Tags

model, refactor, oop, encapsulation

