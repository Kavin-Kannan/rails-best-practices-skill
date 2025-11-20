# Check the return value of "save", otherwise use "save!"

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2012/11/02/check-the-return-value-of-save-otherwise-use-save/)

**Original Article Date**: November 2, 2012

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails ActiveRecord behavior and community knowledge.

## Description

The `save` method on ActiveRecord returns `false` when validation fails and does nothing to persist 
the record. If you don't check the return value, your code may continue as if the record was saved 
when it actually wasn't. If you're confident the record will always be valid, or prefer exceptions 
for invalid records, use `save!` instead, which raises an exception on validation failure.

## Why

- `save` returns `false` silently if validation fails
- Ignoring the return value can lead to data not being saved without your knowledge
- `save!` raises an exception if validation fails, making failures obvious

## Bad Example

```ruby
# Bad - ignores return value
user.save
# User might not be saved, but code continues as if it was
```

## Good Example

```ruby
# Good - checks return value
if user.save
  redirect_to user_path(user)
else
  render :new, status: :unprocessable_entity
end

# Or use save! if you're confident it will always succeed
user.save!  # Raises exception if validation fails
```

## Related Practices

- Always validate user input
- Use strong parameters in controllers

## Tags

active_record, validation, save, error_handling

