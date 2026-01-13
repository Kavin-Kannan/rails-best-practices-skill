# to_s/to_s(:short)

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/08/16/to_s-to_s-short/)

**Original Article Date**: 16 Aug 2010

**Original Author**: Yincan

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

def display_name
        "#{first_name} #{last_name}"...
    end

to

    def to_s
         "#{first_name} #{last_name}"...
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

naming, convention
