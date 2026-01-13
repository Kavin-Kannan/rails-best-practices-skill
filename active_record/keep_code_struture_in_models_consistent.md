# Keep code struture in models consistent

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2011/05/31/keep-code-struture-in-models-consistent/)

**Original Article Date**: 31 May 2011

**Original Author**: Guo Lei

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

One example:
(From top to bottom)

 1. associations
 2. scopes
 3. class methods
 4. validates
 5. callbacks
 6. instance methods

Code example:

    class Article < ActiveRecord::Base
      has_many :comments
      belongs_to :author

      default_scope order("id desc")
      scope :published, where(:published => true)
      scope :created_after, lambda{|time| ["created_at >= ?", time]}

      class << self
        def batch_create(data)
          # ...
        end
      end

      validates :title, :presence => true

      before_create :init_score
      def init_score
        self.score = 10
      end

      def any_instance_method
        # ...
      end

      begin "score related functions" # Group functions by begin .. end
        def add_score(score)
          # ...
        end
      end

    end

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
