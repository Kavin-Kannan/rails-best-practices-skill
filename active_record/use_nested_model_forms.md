# Use Nested Model Forms

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/22/nested-model-forms/)

**Original Article Date**: July 22, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails ActiveRecord features and community knowledge.

## Description

Use `accepts_nested_attributes_for` to make nested model forms much easier. This feature, provided by Rails 2.3+, allows you to create or update associated records through the parent model, simplifying form handling and controller code.

## Why

- Simplifies form handling for associated models
- Reduces controller complexity
- Provides built-in validation support for nested attributes
- Makes it easier to create parent and child records in one transaction
- Follows Rails conventions for handling associations

## Bad Example

```ruby
# Bad - manually handling nested attributes
class User < ApplicationRecord
  has_many :addresses
end

# In controller
def create
  @user = User.new(user_params)
  if @user.save
    address_params.each do |addr|
      @user.addresses.create(addr)
    end
  end
end
```

## Good Example

```ruby
# Good - use accepts_nested_attributes_for
class User < ApplicationRecord
  has_many :addresses
  accepts_nested_attributes_for :addresses, allow_destroy: true, reject_if: :all_blank
end

# In controller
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
  params.require(:user).permit(:name, :email, addresses_attributes: [:id, :street, :city, :_destroy])
end
```

## Related Practices

- Use strong parameters
- Keep controllers thin
- Move model logic into the model

## Tags

model, controller, view, nested_attributes, associations

