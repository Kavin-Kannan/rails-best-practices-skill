# Avoid Overuse of Route Customizations

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/22/overuse-route-customizations/)

**Original Article Date**: July 22, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails routing conventions and community knowledge.

## Description

According to Roy Fielding's RESTful principles, we should use RESTful routes to represent resources and their state. Use the default 7 RESTful actions (index, show, new, create, edit, update, destroy) without overusing route customizations. Custom routes should be the exception, not the rule.

## Why

- RESTful routes follow standard conventions that are familiar to all Rails developers
- Custom routes make the application harder to understand and maintain
- The default 7 actions cover most use cases
- Over-customization breaks RESTful principles and makes routing unpredictable
- Standard routes are easier to test and document

## Bad Example

```ruby
# Bad - too many custom routes
resources :users do
  get 'login', on: :collection
  get 'logout', on: :member
  post 'authenticate', on: :collection
  get 'profile', on: :member
  post 'update_profile', on: :member
  get 'settings', on: :member
  post 'save_settings', on: :member
end
```

## Good Example

```ruby
# Good - use standard RESTful routes
resources :users

# Only add custom routes when absolutely necessary
resources :users do
  get 'profile', on: :member  # Only if it's truly different from show
end

# Or better yet, use nested resources
resources :users do
  resource :profile, only: [:show, :edit, :update]
end
```

## Related Practices

- Use RESTful routes
- Avoid needless deep nesting
- Don't use default route if using RESTful design

## Tags

routes, restful, conventions, rails2

