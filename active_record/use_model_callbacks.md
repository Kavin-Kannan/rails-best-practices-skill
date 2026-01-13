# Use Model Callbacks

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/21/use-model-callback/)

**Original Article Date**: July 21, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails ActiveRecord callbacks and community knowledge.

## Description

Use model callbacks to avoid writing logic code in controllers before or after creating, updating, and destroying a model. Callbacks allow you to encapsulate business logic within the model, keeping controllers thin and making the code more maintainable.

## Why

- Keeps controllers thin and focused on HTTP concerns
- Encapsulates business logic in the model where it belongs
- Makes code more testable and reusable
- Follows the Single Responsibility Principle
- Reduces code duplication across controllers

## Bad Example

```ruby
# Bad - logic in controller
class UsersController < ApplicationController
  def create
    @user = User.new(user_params)
    @user.email = @user.email.downcase
    @user.generate_activation_token
    @user.set_default_role
    if @user.save
      UserMailer.welcome_email(@user).deliver_now
      redirect_to @user
    else
      render :new
    end
  end
end
```

## Good Example

```ruby
# Good - use model callbacks
class User < ApplicationRecord
  before_validation :normalize_email
  before_create :generate_activation_token
  after_create :send_welcome_email
  
  private
  
  def normalize_email
    self.email = email.downcase if email.present?
  end
  
  def generate_activation_token
    self.activation_token = SecureRandom.hex(32)
  end
  
  def send_welcome_email
    UserMailer.welcome_email(self).deliver_now
  end
end

class UsersController < ApplicationController
  def create
    @user = User.new(user_params)
    if @user.save
      redirect_to @user
    else
      render :new
    end
  end
end
```

## Related Practices

- Move model logic into the model
- Keep controllers thin
- Use factory methods for complex creation

## Tags

controller, model, callbacks, business_logic

