# Don't Use Default Route if You Use RESTful Design

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/22/not-use-default-route-if-you-use-restful-design/)

**Original Article Date**: July 22, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails routing security and conventions.

## Description

If you use RESTful design, you should NOT use the default route (`map.connect ':controller/:action/:id'`). The default route can cause security problems and conflicts with RESTful routing conventions. It allows any controller and action to be accessed, which can expose unintended endpoints.

## Why

- Default routes bypass RESTful conventions and security
- They can expose unintended controller actions
- They make routing unpredictable and harder to maintain
- They conflict with RESTful resource-based routing
- They can lead to security vulnerabilities by allowing access to any action

## Bad Example

```ruby
# Bad - using default route with RESTful routes
Rails.application.routes.draw do
  resources :users
  resources :posts
  
  # This is dangerous - allows any controller/action
  match ':controller(/:action(/:id))', via: :all
end
```

## Good Example

```ruby
# Good - only RESTful routes, no default route
Rails.application.routes.draw do
  resources :users
  resources :posts
  
  # Explicit routes only
  root 'home#index'
end
```

## Related Practices

- Use RESTful routes
- Avoid overuse of route customizations
- Restrict auto-generated routes

## Tags

routes, restful, security, rails2

