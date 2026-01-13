# Fetch current user in models

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/08/23/fetch-current-user-in-models/)

**Original Article Date**: 23 Aug 2010

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

class User < ActiveRecord::Base
      def self.current
        Thread.current[:user]
      end
      def self.current=(user)
        Thread.current[:user] = user
      end
    end

As you seen, we add two class methods to User model, User.current to fetch the current user and User.current= to assign the current user. So what you need to do is to assign the current user in User model every request you need a current user. Such as

    class ApplicationController < ActionController::Base
        def set_current_user
          User.current = current_user
        end
    end

    class PostsController < ApplicationController
      before_filter :require_user # require_user will set the current_user in controllers
      before_filter :set_current_user
    end

Now you can easily fetch the current_user in models by User.current, enjoy it!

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
