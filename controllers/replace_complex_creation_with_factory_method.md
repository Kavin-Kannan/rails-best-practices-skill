# Replace Complex Creation with Factory Method

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/21/replace-complex-creation-with-factory-method/)

**Original Article Date**: 21 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    class InvoicesController < ApplicationController
      def create
        @invoice = Invoice.new(params[:invoice])
        @invoice.address = current_user.address
        @invoice.phone = current_user.phone
        @invoice.vip = (@invoice.amount > 1000)

        if Time.now.day > 15
          @invoice.delivery_time = Time.now + 2.month
        else
          @invoice.delivery_time = Time.now + 1.month
        end

        @invoice.save
      end
    end

The logic to create an invoice is too complex, it makes InvoicesController a bit difficult to read. And the controller should not know too much things about how to create a model, we should move the the logic of creating an invoice into the Invoice model.

Refactor
--------

    class Invoice < ActiveRecord::Base
      def self.new_by_user(params, user)
        invoice = self.new(params)
        invoice.address = user.address
        invoice.phone = user.phone
        invoice.vip = (invoice.amount > 1000)

        if Time.now.day > 15
          invoice.delivery_time = Time.now + 2.month
        else
          invoice.delivery_time = Time.now + 1.month
        end
      end
    end

    class InvoicesController < ApplicationController
      def create
        @invoice = Invoice.new_by_user(params[:invoice], current_user)
        @invoice.save
      end
    end

Now we define a new_by_user method in Invoice model, it takes charge of the invoice creation. So the InvoicesController can just call the new_by_user method to build the invoice object.

Keep in mind the principle "Skinny Controller, Fat Model"

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

controller, model
