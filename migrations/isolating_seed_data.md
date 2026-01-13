# Isolating Seed Data

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/24/isolating-seed-data/)

**Original Article Date**: 24 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    class CreateRoles < ActiveRecord::Migration
      def self.up
        create_table "roles", :force => true do |t|
          t.string :name
        end

        ["admin", "author", "editor", "account"].each do |name|
          Role.create!(:name => name)
        end
      end

      def self.down
        drop_table "roles"
      end
    end

Before, we always insert data in migrations, which is not a good approach, it clutters up the migrations. The better way is to move all the data creations from migration files into seed.rb

Refactor
--------

    # db/seeds.rb (Rails 2.3.4)
    ["admin", "author", "editor", "account"].each do |name|
      Role.create!(:name => name)
    end

    rake db:seed

    # lib/tasks/dev.rake (before Rails 2.3.4)
    namespace :dev do

      desc "Setup seed data"
      task :setup => :environment do
        ["admin", "author", "editor", "account"].each do |name|
          Role.create!(:name => name)
        end
      end
    end

    rake dev:setup

That's it, all the seed data are concentrated in one file, it's easy to maintain.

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
