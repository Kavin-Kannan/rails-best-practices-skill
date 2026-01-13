# Move code into controller

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/24/move-code-into-controller/)

**Original Article Date**: 24 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    <% @posts = Post.find(:all) %>
    <% @posts.each do |post| %>
      <%=h post.title %>
      <%=h post.content %>
    <% end %>

According to MVC architecture, there should not be logic codes in view. The posts finder should not exist in view, please move it into controller.

Refactor
--------

    class PostsController < ApplicationController
      def index
        @posts = Post.find(:all)
      end
    end

Now we move the posts finder into controller, we can use the @posts directly in view.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

controller, view
