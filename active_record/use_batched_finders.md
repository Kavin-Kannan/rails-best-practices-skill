# Use Batched Finders for Large Data Queries

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/09/09/use-batched-finder-for-large-data-query/)

**Original Article Date**: September 9, 2010

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails ActiveRecord performance and community knowledge.

## Description

For large datasets, use batched finders like `find_each` or `find_in_batches` instead of loading all records into memory at once. These methods process records in batches, reducing memory usage and improving performance.

## Why

- Prevents loading thousands of records into memory at once
- Reduces memory footprint for large datasets
- Improves application performance
- Prevents timeouts on large queries
- More efficient for processing large collections

## Bad Example

```ruby
# Bad - loads all records into memory
User.all.each do |user|
  user.send_newsletter
end

# This can cause memory issues with thousands of users
```

## Good Example

```ruby
# Good - uses batched finder
User.find_each do |user|
  user.send_newsletter
end

# Or with custom batch size
User.find_each(batch_size: 100) do |user|
  user.send_newsletter
end

# Or use find_in_batches for more control
User.find_in_batches(batch_size: 500) do |batch|
  batch.each do |user|
    user.send_newsletter
  end
end
```

## Related Practices

- Avoid N+1 queries
- Use appropriate eager loading
- Monitor query performance

## Tags

active_record, performance, query, batch, memory

