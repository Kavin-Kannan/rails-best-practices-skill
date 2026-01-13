# Move code into helper

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/24/move-code-into-helper/)

**Original Article Date**: 24 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    <%= select_tag :state, options_for_select( [[t(:draft), "draft"],
                                                [t(:published), "published"]],
                                               params[:default_state] ) %>

The options for state select is a bit complex in view, let's move it into helper.

Refactor
--------

    <%= select_tag :state, options_for_post_state(params[:default_state]) %>

    # app/helpers/posts_helper.rb
    def options_for_post_state(default_state)
      options_for_select( [[t(:draft), "draft"], [t(:published), "published"]],
                          default_state )
    end

The view code is clean now, we can just call the helper method to load all needed options.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

view, helper
