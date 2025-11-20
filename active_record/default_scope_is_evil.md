# default_scope is evil

**Source**: [rails-bestpractices.com](https://rails-bestpractices.com/posts/2013/06/15/default-scope-is-evil/)

**Date**: June 15, 2013

**Author**: Richard Huang

## Description

ActiveRecord provides `default_scope` to set a default scope for all operations on the model. It looks convenient at first, but will lead to some unexpected behaviors. We should avoid using it.

## Why

- `default_scope` applies to ALL queries, including associations
- Can cause unexpected behavior when chaining scopes
- Makes it hard to query all records (including soft-deleted ones)
- Can interfere with `unscoped` and other ActiveRecord methods
- Makes code harder to understand and debug

## Bad Example

```ruby
# Bad - default_scope affects all queries
class User < ApplicationRecord
  default_scope { where(active: true) }
end

# This will always filter by active: true, even when you don't want to
User.all  # Only returns active users
user.posts  # Only returns posts from active users
```

## Good Example

```ruby
# Good - use explicit scopes
class User < ApplicationRecord
  scope :active, -> { where(active: true) }
  scope :inactive, -> { where(active: false) }
end

# Explicit and clear
User.active.all
User.inactive.all
User.all  # Returns all users
```

## Related Practices

- Use explicit scopes instead
- Consider using `unscoped` if you must use `default_scope`

## Tags

active_record, scope, query, model

