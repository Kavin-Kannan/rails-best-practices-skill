# Use I18n.localize for date/time formating

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/08/06/use-i18n-localize-for-date-time-formating/)

**Original Article Date**: 06 Aug 2010

**Original Author**: Ng Tze Yang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

I18n.localize(Time.now) # using :default format
    I18n.localize(Time.now, :format => :short) # using short format

    I18n.localize(Date.today) # using :default format
    I18n.localize(Date.today, :format => :short) # using short format

In view layer, u can replace the verbose I18n.localize(...) with just shorthand l(...).

All u need is to have the appropriate yml data file under config/locales, the resources at http://github.com/svenfuchs/rails-i18n/tree/master/rails/locale/ provides a good starting point.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

I18n
