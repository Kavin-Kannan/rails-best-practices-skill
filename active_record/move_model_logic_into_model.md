# Move Model Logic into the Model

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/21/move-model-logic-into-the-model/)

**Original Article Date**: July 21, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about MVC architecture and Rails conventions.

## Description

In the MVC model, the controller should be simple, and business logic is the model's responsibility. We should move logic from the controller into the model. This follows the "Fat Model, Skinny Controller" principle and keeps concerns properly separated.

## Why

- Controllers should handle HTTP requests/responses, not business logic
- Models are the appropriate place for business rules and data manipulation
- Makes code more testable and reusable
- Follows MVC architecture principles
- Reduces controller complexity

## Bad Example

```ruby
# Bad - business logic in controller
class UsersController < ApplicationController
  def update
    @user = User.find(params[:id])
    @user.name = params[:user][:name]
    @user.email = params[:user][:email]
    
    # Business logic in controller
    if @user.email_changed?
      @user.email_verified = false
      @user.send_verification_email
    end
    
    if @user.save
      redirect_to @user
    else
      render :edit
    end
  end
end
```

## Good Example

```ruby
# Good - business logic in model
class User < ApplicationRecord
  before_save :handle_email_change
  
  def update_email(new_email)
    self.email = new_email
    save
  end
  
  private
  
  def handle_email_change
    if email_changed? && !email_verified?
      self.email_verified = false
      send_verification_email
    end
  end
  
  def send_verification_email
    UserMailer.verification_email(self).deliver_now
  end
end

class UsersController < ApplicationController
  def update
    @user = User.find(params[:id])
    if @user.update(user_params)
      redirect_to @user
    else
      render :edit
    end
  end
end
```

## Related Practices

- Keep controllers thin
- Use model callbacks
- Tell, don't ask

## Tags

controller, model, mvc, business_logic, architecture

