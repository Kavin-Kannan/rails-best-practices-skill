# Replace Complex Creation with Factory Method

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/21/replace-complex-creation-with-factory-method/)

**Original Article Date**: July 21, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails design patterns and community knowledge.

## Description

Sometimes you will build a complex model with params, current_user, and other logic in the controller, but this makes your controller too big. You should move this complex creation logic into the model with a factory method (class method) that encapsulates all the creation logic.

## Why

- Keeps controllers thin and focused
- Encapsulates complex creation logic in one place
- Makes the code more testable
- Reusable across different controllers
- Follows the Single Responsibility Principle

## Bad Example

```ruby
# Bad - complex creation in controller
class OrdersController < ApplicationController
  def create
    @order = Order.new(order_params)
    @order.user = current_user
    @order.status = 'pending'
    @order.order_number = generate_order_number
    @order.total = calculate_total(order_params[:items])
    @order.apply_discount(current_user.discount_code) if current_user.discount_code
    @order.set_shipping_address(current_user.default_address)
    
    if @order.save
      OrderMailer.confirmation(@order).deliver_now
      redirect_to @order
    else
      render :new
    end
  end
end
```

## Good Example

```ruby
# Good - use factory method
class Order < ApplicationRecord
  belongs_to :user
  
  def self.create_from_params(params, user)
    order = new(params)
    order.user = user
    order.status = 'pending'
    order.order_number = generate_order_number
    order.total = calculate_total(params[:items])
    order.apply_discount(user.discount_code) if user.discount_code
    order.set_shipping_address(user.default_address)
    
    if order.save
      OrderMailer.confirmation(order).deliver_now
    end
    
    order
  end
  
  private
  
  def self.generate_order_number
    "ORD-#{Time.current.strftime('%Y%m%d')}-#{SecureRandom.hex(4).upcase}"
  end
end

class OrdersController < ApplicationController
  def create
    @order = Order.create_from_params(order_params, current_user)
    if @order.persisted?
      redirect_to @order
    else
      render :new
    end
  end
end
```

## Related Practices

- Move model logic into the model
- Keep controllers thin
- Use model callbacks

## Tags

controller, model, factory_method, design_pattern

