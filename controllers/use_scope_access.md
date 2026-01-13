# Use Scope Access

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/20/use-scope-access/)

**Original Article Date**: July 20, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails authorization patterns and community knowledge.

## Description

You can use scope access to avoid checking permissions by comparing the owner of an object with current_user in the controller. Instead of manually checking ownership in controllers, use scopes or methods that automatically filter records based on the current user's access.

## Why

- Reduces controller complexity
- Encapsulates authorization logic in the model
- Makes code more reusable and testable
- Follows DRY principle
- Centralizes permission checking logic

## Bad Example

```ruby
# Bad - manual permission checking in controller
class PostsController < ApplicationController
  def show
    @post = Post.find(params[:id])
    unless @post.user_id == current_user.id || current_user.admin?
      redirect_to posts_path, alert: "Not authorized"
      return
    end
  end
  
  def update
    @post = Post.find(params[:id])
    unless @post.user_id == current_user.id
      redirect_to posts_path, alert: "Not authorized"
      return
    end
    @post.update(post_params)
  end
end
```

## Good Example

```ruby
# Good - use scope access
class Post < ApplicationRecord
  belongs_to :user
  
  scope :accessible_by, ->(user) {
    where(user: user).or(where(public: true))
  }
  
  scope :editable_by, ->(user) {
    where(user: user)
  }
  
  def editable_by?(user)
    user_id == user.id || user.admin?
  end
end

class PostsController < ApplicationController
  def show
    @post = Post.accessible_by(current_user).find(params[:id])
  rescue ActiveRecord::RecordNotFound
    redirect_to posts_path, alert: "Not authorized"
  end
  
  def update
    @post = Post.editable_by(current_user).find(params[:id])
    if @post.update(post_params)
      redirect_to @post
    else
      render :edit
    end
  rescue ActiveRecord::RecordNotFound
    redirect_to posts_path, alert: "Not authorized"
  end
end
```

## Related Practices

- Keep controllers thin
- Move model logic into the model
- Use strong parameters

## Tags

controller, authorization, scope, security

