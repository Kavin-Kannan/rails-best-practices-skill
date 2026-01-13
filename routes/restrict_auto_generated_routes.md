# Restrict Auto-Generated Routes

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2011/08/19/restrict-auto-generated-routes/)

**Original Article Date**: August 19, 2011

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails routing conventions and community knowledge.

## Description

Restrict auto-generated routes to only those that are necessary using `only:` or `except:` options. This improves routing performance, reduces the number of routes to maintain, and makes the application more secure by not exposing unnecessary endpoints.

## Why

- Improves routing performance
- Reduces maintenance burden
- Enhances security by limiting exposed endpoints
- Makes routes file more readable
- Follows the principle of minimal surface area

## Bad Example

```ruby
# Bad - generates all 7 RESTful actions even if not needed
resources :users
resources :posts
resources :comments

# This creates routes for actions you might not use
```

## Good Example

```ruby
# Good - restrict to only needed actions
resources :users, only: [:index, :show, :create, :update]
resources :posts, only: [:index, :show, :create, :update, :destroy]
resources :comments, except: [:new, :edit]

# Or use only for read-only resources
resources :articles, only: [:index, :show]
```

## Related Practices

- Use RESTful routes
- Avoid overuse of route customizations
- Don't use default route if using RESTful design

## Tags

routes, restful, security, performance

