# Replace instance variable with local variable

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/24/replace-instance-variable-with-local-variable/)

**Original Article Date**: 24 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

By passing the required data in as locals you create self-documenting requirements for each view
partial. It also helps to see where else it is rendered and what locals are required.

Bad Smell
---------

    class PostsController < ApplicationController
      def show
        @post = Post.find(params[:id])
      end
    end

    <%= render :partial => "sidebar" %>

In this example, the partial sidebar can use the instance variable @post, but we can't know what's the instance variable @post without checking the controller codes. Let's use the local variable instead.

Refactor
--------

    <%= render :partial => "sidebar", :locals => { :post => @post } %>

or

    <%= render "sidebar", :post => @post %>

Now we can use the local variable post in partial, it is much simpler.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

view
