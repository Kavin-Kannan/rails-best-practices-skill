# Use caching !

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/25/use-caching/)

**Original Article Date**: 25 Jul 2010

**Original Author**: Gregory Durelle

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

In your production.rb file add :

    config.action_controller.perform_caching = true
    config.action_controller.cache_store = :file_store, RAILS_ROOT+"/tmp/cache/"
    config.action_controller.page_cache_directory = RAILS_ROOT+"/public/cache/"

And in the controllers where you want to activate page caching just add :

    caches_page :index, :help, :home, :faq

And that's it !
Next time you'll access the cached pages without requesting your rails server.

For more advanced info just read the guide :

[http://guides.rubyonrails.org/caching_with_rails.html][1]


  [1]: http://guides.rubyonrails.org/caching_with_rails.html

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

cache
