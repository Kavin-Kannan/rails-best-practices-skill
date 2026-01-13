# Use query attribute

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/10/03/use-query-attribute/)

**Original Article Date**: 03 Oct 2010

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    <% if @user.login.blank? %>
      <%= link_to 'login', new_session_path %>
    <% end %>

    <% if @user.login.present? %>
      <%= @user.login %>
    <% end %>

It's not bad, but rails provides a cleaner way, we should use query attributes to make codes simpler

Refactor
--------

    <% unless @user.login? %>
      <%= link_to 'login', new_session_path %>
    <% end %>

    <% if @user.login? %>
      <%= @user.login %>
    <% end %>

As you seen, the query attribute is almost the same as the present? method call on attribute, or the opposite of blank? method call. Each attribute of ActiveRecord's model has a query method, so you don't need to use the present? or blank? for ActiveRecord's attributes.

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
