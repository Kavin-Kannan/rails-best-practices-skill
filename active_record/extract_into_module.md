# Extract into Module

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/24/extract-into-module/)

**Original Article Date**: 24 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

Before Refactor
---------------

    class User < ActiveRecord::Base
      validates_presence_of :cellphone
      before_save :parse_cellphone

      def parse_cellphone
        # do something
      end
    end

As you see, User model has a presence validation of cellphone and a before save callback parse_cellphone, they are related and can be abstracted into a module.

After Refactor
--------------

    module HasCellphone
      def self.included(base)
        base.validates_presence_of :cellphone
        base.before_save :parse_cellphone
      end

      def parse_cellphone
        # do something
      end
    end

    class User < ActiveRecord::Base
      include HasCellphone
    end

Now we extract the cellphone related validation and  callback into the HasCellphone module, so we can only include HasCellphone module in User model to add the ability of validation and callback.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

model
