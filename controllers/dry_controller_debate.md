# DRY Controller (debate)

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/24/dry-controller-and-debate/)

**Original Article Date**: 24 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    class PostsController < Applicationcontroller
      def index
        @posts = Post.all
      end

      def show
        @post = Post.find(params[:id])
      end

      def new
        @post = Post.new
      end

      def create
        @post.create(params[:post])
        redirect_to post_path(@post)
      end

      def edit
        @post = Post.find(params[:id])
      end

      def update
        @post = Post.find(params[:id])
        @post.update_attributes(params[:post])
        redirect_to post_path(@post)
      end

      def destroy
        @post = Post.find(params[:id])
        @post.destroy
        redirect_to posts_path
      end
    end

For CRUD resources, you always write the 7 actions with duplicated codes.

After Refactor
--------------

    class PostsController < InheritedResources::Base
      # magic!! nothing here!
    end

Using [inherited_resources][1] gem, you can avoid repeating yourself, the controller files are really clean.

Updated: thanks @carlosantoniodasilva

Updated: Add debate

  [1]: http://github.com/josevalim/inherited_resources

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

controller, plugin
