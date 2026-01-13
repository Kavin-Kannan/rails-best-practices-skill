# Double-check your migrations

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/26/double-check-your-migrations/)

**Original Article Date**: 26 Jul 2010

**Original Author**: Jaime Iniesta

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

When I create a new migration, I like to do a little sanity check to be sure it works on both ways and it's free of typos or other errors. I just mean:

    rake db:migrate
    rake db:rollback
    rake db:migrate

Or better and simpler:

    rake db:migrate
    rake db:migrate:redo

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

migration
