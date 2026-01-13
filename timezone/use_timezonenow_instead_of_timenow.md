# Use Time.zone.now instead of Time.now

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2014/10/22/use-time-zone-now-instead-of-time-now/)

**Original Article Date**: 22 Oct 2014

**Original Author**: Dan Kohn

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

Using default Ruby `Time`, `Date` and `DateTime` classes will not show times in the time zone specified by `config.time_zone` in `application.rb`.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

```ruby
Using default Ruby `Time`, `Date` and `DateTime` classes will not show times in the time zone specified by `config.time_zone` in `application.rb`.

    Time.zone = "Alaska"
    Time.now
    Date.today

These show the local time, not the time in Alaska (unless you're already in Alaska).
```

## Good Example

```ruby
You should instead use ActiveSupport methods of `Time.zone` to pickup the Rails time zone.

    Time.zone.now
    Time.zone.today

This is well-described in [The Exhaustive Guide to Rails Time Zones](http://danilenko.org/2012/7/6/rails_timezones/). This should be easy to write a `rails_best_practice` rule to implement.

Time zone bugs are particularly tricky when the production server is set to a different time zone (often UTC) than the development machine. Using 'Time.zone` avoids this breakdown of dev/prod parity.
```

## Related Practices

[Related practices - to be identified]

## Tags

timezone
