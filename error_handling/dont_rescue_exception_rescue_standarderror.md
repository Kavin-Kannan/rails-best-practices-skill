# Don't rescue Exception, rescue StandardError

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2012/11/01/don-t-rescue-exception-rescue-standarderror/)

**Original Article Date**: 01 Nov 2012

**Original Author**: Richard Bradley

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

Explicitly rescuing `Exception` will rescue even not normally recoverable errors such as SyntaxError, LoadError, and Interrupt.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

```ruby
Explicitly rescuing `Exception` will rescue even not normally recoverable errors such as SyntaxError, LoadError, and Interrupt.

    begin
      foo
    rescue Exception => e
      logger.warn "Unable to foo, will ignore: #{e}"
    end
```

## Good Example

```ruby
If you omit the `Exception` type qualifier, then Ruby will catch only `StandardError`, which is probably what you want:

    begin
      foo
    rescue => e
      logger.warn "Unable to foo, will ignore: #{e}"
    end

See also <http://stackoverflow.com/questions/10048173/why-is-it-bad-style-to-rescue-exception-e-in-ruby>
```

## Related Practices

[Related practices - to be identified]

## Tags

rescue, exception
