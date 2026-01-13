# Writing specs for 3rd party declaratives

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/26/writing-specs-for-3rd-party-declaratives/)

**Original Article Date**: 26 Jul 2010

**Original Author**: Ng Tze Yang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

# app/models/user.rb
    model User < ActiveRecord::Base
      acts_as_authentic
    end

    # spec/models/user_spec.rb
    describe User do
      include RailsBestPractices::Macros
      should_act_as_authentic
    end

Building upon wat we already have in [write ur own spec macros][1]:

    # spec/macros.rb
    module RailsBestPractices::Macros::ClassMethods

        def should_act_as_authentic
           should_include_module 'should be acting as authentic', /Authlogic::ActsAsAuthentic::/
        end

        private

          def should_include_module(description, module_name_or_regexp)

             # Calling of 3rd party declarative usually have the side effect of including extra module(s)
             # from the lib, we want to ignore the ones included by a basic model (with no declaratives called),
             # and grab only those extra modules, specific for the context class
             basic_included_modules = Class.new(ActiveRecord::Base).included_modules
             klass_included_modules = context_klass.included_modules
             extra_modules = (klass_included_modules - basic_included_modules).map(&:to_s)

             it(description) do
               case module_name_or_regexp
               when Regexp
                 extra_modules.any?{|mod| mod =~ module_name_or_regexp }.should be_true
               else
                 extra_modules.should include(module_name_or_regexp.to_s)
               end
             end
          end

    end

  [1]: http://rails-bestpractices.com/posts/30-write-ur-own-spec-macros

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

rspec
