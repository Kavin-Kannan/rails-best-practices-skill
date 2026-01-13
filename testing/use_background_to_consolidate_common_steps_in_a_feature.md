# Use 'Background' to consolidate common steps in a feature

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/27/use-background-to-consolidate-common-steps-in-a-feature/)

**Original Article Date**: 27 Jul 2010

**Original Author**: Ng Tze Yang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

Scenario: Accessing create post page
      Given I am already signed in as "flyerhzm"
      When I follow "Submit"
      Then I should see "Share a Rails Best Practice" page

    Scenario: Successful create with valid info
      Given I am already signed in as "flyerhzm"
      And I follow "Submit"
      And I fill in the following:
      # (more steps)

After:

    Background:
      Given I am already signed in as "flyerhzm"
      And I follow "Submit"

    Scenario: Accessing create post page
      Then I should see "Share a Rails Best Practice" page

    Scenario: Successful create with valid info
      Given I fill in the following:
      # (more steps)

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

cucumber
