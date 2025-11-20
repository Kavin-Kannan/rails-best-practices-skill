# Don't modify the params hash

**Source**: [rails-bestpractices.com](https://rails-bestpractices.com/posts/2013/09/18/dont-modify-the-params-hash/)

**Date**: September 18, 2013

**Author**: David Davis

## Description

The params hash contains all the data that was submitted from a request. If you modify it, later code won't have access to it. Instead, copy the params hash and modify the copy.

## Why

- The params hash is used throughout the request lifecycle
- Modifying it directly affects all code that uses params later
- Can cause bugs when filters or other code expect original params
- Makes debugging difficult

## Bad Example

```ruby
# Bad - modifies params directly
def create
  params[:user][:email].downcase!  # Modifies original params
  @user = User.create(params[:user])
  # Later code might not have access to original email
end
```

## Good Example

```ruby
# Good - copies params first
def create
  user_params = params[:user].dup
  user_params[:email] = user_params[:email].downcase
  @user = User.create(user_params)
end

# Or use strong parameters (even better)
def create
  user_params = user_params.require(:user).permit(:email, :name)
  user_params[:email] = user_params[:email].downcase
  @user = User.create(user_params)
end
```

## Related Practices

- Use strong parameters
- Keep controllers thin

## Tags

controller, params, strong_parameters

