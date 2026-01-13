# Use model callback

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/21/use-model-callback/)

**Original Article Date**: 21 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    <% form_for @post do |f| %>
      <%= f.text_field :content %>
      <%= check_box_tag 'auto_tagging' %>
    <% end %>

    class PostsController < ApplicationController
      def create
        @post = Post.new(params[:post])

        if params[:auto_tagging] == '1'
          @post.tags = AsiaSearch.generate_tags(@post.content)
        else
          @post.tags = ""
        end

        @post.save
      end
    end

In this example, if user clicks the checkbox auto_tagging, we will generate tags according to the content of post, then assign the tags to the post before saving the post. We can move the tags assignment codes into the model by using model callback.

Refactor
--------

    class Post < ActiveRecord::Base
      attr_accessor :auto_tagging
      before_save :generate_tagging

      private
      def generate_taggings
        return unless auto_tagging == '1'
        self.tags = Asia.search(self.content)
      end
    end

    <% form_for @post do |f| %>
      <%= f.text_field :content %>
      <%= f.check_box :auto_tagging %>
    <% end %>

    class PostsController < ApplicationController
      def create
        @post = Post.new(params[:post])
        @post.save
      end
    end

As you see, we create a before_save callback generate_tagging in Post model, it generates and assigns tags if user clicks the auto_tagging checkbox. Then PostsController has no needs to take care of the model logic.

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
