# Rails Best Practices Index

Complete index of all Rails best practices from [rails-bestpractices.com](https://rails-bestpractices.com/).

## Timezone

- [Use Time.zone.now instead of Time.now](timezone/use_time_zone_now.md)
- Avoid time_ago_in_words (use client-side JavaScript)

## ActiveRecord

- [Check the return value of "save", otherwise use "save!"](active_record/check_save_return_value.md)
- [default_scope is evil](active_record/default_scope_is_evil.md)
- [Avoid N+1 Queries](performance/avoid_n_plus_one_queries.md)
- Use batched finders (find_each, find_in_batches) for large datasets
- Use appropriate eager loading (includes, preload, eager_load)

## Controllers

- [Don't modify the params hash](controllers/dont_modify_params_hash.md)
- Restrict auto-generated routes (use only: or except:)
- Use strong parameters
- Keep controllers thin

## Error Handling

- [Don't rescue Exception, rescue StandardError](error_handling/dont_rescue_exception.md)
- Be specific with exception handling
- Let system exceptions propagate

## Code Organization

- [Tell, don't ask](code_organization/tell_dont_ask.md)
- Use namespaced models
- Remove empty helpers
- Follow DRY principle
- Single responsibility principle

## Views

- Replace instance variables with local variables in partials
- Avoid time_ago_in_words (use client-side JavaScript)

## Migrations

- Use say and say_with_time in migrations
- Make migrations reversible when possible

## Security

- Pay attention to security
- Prevent SQL injection
- Prevent XSS attacks
- Use CSRF protection
- Implement proper authentication/authorization

## Code Quality

- Remove trailing whitespace
- Follow DRY principle
- Single responsibility principle
- Follow Rails conventions

## Performance

- [Avoid N+1 Queries](performance/avoid_n_plus_one_queries.md)
- Use appropriate eager loading
- Use caching strategies
- Monitor query performance
- Use batched finders for large datasets

## Testing

- Write comprehensive tests
- Test edge cases
- Follow RSpec best practices
- Maintain good test coverage

## General

- Follow Rails conventions
- Use RESTful routes
- Follow naming conventions
- Use appropriate Rails patterns (services, models, controllers, etc.)

## Source

All practices are sourced from [rails-bestpractices.com](https://rails-bestpractices.com/).

## How to Use

1. **For Development**: Reference practices when writing code
2. **For Code Review**: Check code against these practices
3. **For CI/CD**: Integrate checks into your pipeline
4. **For Team**: Use as coding standards

## Contributing

When adding new practices:
1. Create a markdown file in the appropriate category
2. Include: title, description, examples, and source link
3. Update this index
4. Follow the existing format

