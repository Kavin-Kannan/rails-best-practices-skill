# Namespaced models

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2011/05/31/namespaced-models/)

**Original Article Date**: 31 May 2011

**Original Author**: Guo Lei

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

You can add as many directories as you like and then ask Rails to load the files by adding them to autoload_paths (load_paths in Rails2).

      # config/application.rb
      class Application < Rails::Application
        config.autoload_paths += %W(#{Rails.root}/app/models/pets)
      end

Now you can have dog.rb, cat.rb & any_animal_you_like.rb inside /app/models/pets directory.
Notice that the directory name can not be the same with any model's name. Otherwise there will be wired exceptions.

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
