# Fix N+1 Queries

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/25/fix-n-1-queries/)

**Original Article Date**: 25 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    # model
    class User < ActieRecord::Base
        has_one :car
    end
    -
    class Car < ActiveRecord::Base
        belongs_to :user
    end

Bad Smell
---------

    # your controller
    def index
      @users = User.paginate( :page => params[:page], :per_page => 20 )
    end

    # view
    <% @users.each do |user| %>
       <%= user.car.name %>
    <% end %>

When @users.each in view, it cause N+1 queries. (N is 20 in this case)

Refactor
--------

    # your controller
    def index
      @users = User.paginate( :include => :car, :page => params[:page], :per_page => 20 )
    end

Add :include into query, so the number of queries reduces to only 2.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

model, plugin
