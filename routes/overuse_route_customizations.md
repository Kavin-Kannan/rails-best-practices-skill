# Overuse route customizations

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/22/overuse-route-customizations/)

**Original Article Date**: 22 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    map.resources :posts, :member => { :comments => :get,
                                       :create_comment => :post,
                                       :update_comment => :put,
                                       :delete_comment => :delete }

According to Roy Fieldingâ€™s doctoral thesis, we should use restful routes to represent the resource and its state. Use the default 7 actions(index, show, new, edit, create, update and destroy) without overusing route customizations. The solution to solve the overuse route customizations is to find another resources

Refactor
--------

    map.resources :posts do |post|
      post.resources :comments
    end

So we use a new resources comments to avoid customization route create_comment, update_comment and delete_comment for resources post. Remember to use the default 7 actions for routes as possible as you can.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

rails2, route
