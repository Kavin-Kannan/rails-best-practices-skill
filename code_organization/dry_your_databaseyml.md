# DRY your database.yml

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/28/dry-your-database-yml/)

**Original Article Date**: 28 Jul 2010

**Original Author**: Eric Anderson

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

development: &sqlite
      adapter: sqlite3
      database: db/development.sqlite3
      pool: 5
      timeout: 5000
    test:
      <<: *sqlite
      database: db/test.sqlite3
    staging: &mysql
      adapter: mysql
      encoding: utf8
      socket: /tmp/mysql.sock
      username: admin
      password: password
      database: staging
    production:
      <<: *mysql
      database: production

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

DRY, config
