# Add Model Virtual Attribute

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/21/add-model-virtual-attribute/)

**Original Article Date**: July 21, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails ActiveRecord attributes and community knowledge.

## Description

Do not assign the model's attributes directly in the controller. Add model virtual attributes (attributes that don't correspond to database columns) to move the assignment logic to the model. This keeps controllers clean and encapsulates attribute handling logic.

## Why

- Keeps controllers thin
- Encapsulates attribute assignment logic in the model
- Makes the code more maintainable and testable
- Allows for validation and transformation of virtual attributes
- Follows the principle of moving logic to models

## Bad Example

```ruby
# Bad - direct attribute assignment in controller
class UsersController < ApplicationController
  def create
    @user = User.new(user_params)
    @user.full_name = "#{params[:user][:first_name]} #{params[:user][:last_name]}"
    @user.display_name = params[:user][:username] || params[:user][:email]
    
    if @user.save
      redirect_to @user
    else
      render :new
    end
  end
end
```

## Good Example

```ruby
# Good - use virtual attributes
class User < ApplicationRecord
  attr_accessor :first_name, :last_name, :username
  
  before_save :set_full_name, :set_display_name
  
  def full_name
    "#{first_name} #{last_name}".strip
  end
  
  private
  
  def set_full_name
    self.name = full_name if first_name.present? || last_name.present?
  end
  
  def set_display_name
    self.display_name = username.presence || email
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
  
  private
  
  def user_params
    params.require(:user).permit(:first_name, :last_name, :username, :email)
  end
end
```

## Related Practices

- Move model logic into the model
- Keep controllers thin
- Use model callbacks

## Tags

controller, model, virtual_attributes, attributes

