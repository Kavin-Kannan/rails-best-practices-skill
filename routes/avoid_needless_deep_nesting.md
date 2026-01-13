# Avoid Needless Deep Nesting

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/22/needless-deep-nesting/)

**Original Article Date**: July 22, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails routing design and community knowledge.

## Description

Some developers define 3 or more levels of nested routes. This is a kind of over-design and is not recommended. Deep nesting makes routes complex, URLs long, and controllers harder to work with. Keep nesting to 1-2 levels maximum.

## Why

- Deep nesting creates unnecessarily long and complex URLs
- It makes controllers harder to understand and maintain
- It can lead to performance issues with complex route matching
- Most use cases can be handled with shallow nesting or separate resources
- It violates the principle of simplicity

## Bad Example

```ruby
# Bad - 3+ levels of nesting
resources :companies do
  resources :departments do
    resources :teams do
      resources :members do
        resources :tasks do
          resources :comments
        end
      end
    end
  end
end

# Results in: /companies/1/departments/2/teams/3/members/4/tasks/5/comments/6
```

## Good Example

```ruby
# Good - limit nesting to 1-2 levels
resources :companies do
  resources :departments, shallow: true do
    resources :teams, shallow: true
  end
end

resources :members do
  resources :tasks, shallow: true
end

resources :tasks do
  resources :comments
end

# Or use separate resources with associations
resources :companies
resources :departments
resources :teams
resources :members
resources :tasks do
  resources :comments
end
```

## Related Practices

- Use RESTful routes
- Avoid overuse of route customizations
- Keep controllers thin

## Tags

routes, nesting, restful, design, rails2

