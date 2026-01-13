# Move code into model

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/24/move-code-into-model/)

**Original Article Date**: 24 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    <% if current_user && (current_user == @post.user ||
                           @post.editors.include?(current_user)) %>
      <%= link_to 'Edit this post', edit_post_url(@post) %>
    <% end %>

In this example, we check the edit permission in view with a complex code, but complex logic codes should not be placed in view, we should move it to model.

Refactor
--------

    <% if @post.editable_by?(current_user)) %>
      <%= link_to 'Edit this post', edit_post_url(@post) %>
    <% end %>

    class Post < ActiveRecord::Base
      def editable_by?(user)
        user && (user == self.user || self.editors.include?(user))
      end
    end

Now it's clear that we move the permission logic into editable_by? method in model, that makes the view code more readable and we can easily reuse the editable_by? logic in other view files.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

model, view
