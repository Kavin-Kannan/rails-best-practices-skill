# Pay more attentions on security

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2013/03/22/pay-more-attentions-on-security/)

**Original Article Date**: 22 Mar 2013

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

Although rails provides a lot of ways to avoid security issues, you need to keep in mind that you must not trust anything that user input, it can contain a script, a sql or anything that may hurt your system. Check out [rails security guide page](http://guides.rubyonrails.org/security.html) for more

I'd like to introduce a tool that can help you find out security issues in your rails repositories, it's [brakeman](https://github.com/presidentbeef/brakeman). It will statically analyze your rails repo code, then tell you the potential security issues, it's awesome. I also created a service based on it, [rails-brakeman.com](http://rails-bestpractices.com), it will analyze source code after you push to github and then send a email notification.

I'm glad to hear more methods and tools you used to make your rails websites secure.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

security
