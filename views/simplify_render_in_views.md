# Simplify render in views

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/12/04/simplify-render-in-views/)

**Original Article Date**: 04 Dec 2010

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

Render simple partial
================

**Before**

    <%= render :partial => 'sidebar' %>
    <%= render :partial => 'shared/sidebar' %>

**After**

    <%= render 'sidebar' %>
    <%= render 'shared/sidebar' %>

Render partial with object
===================

**Before**

    <%= render :partial => 'posts/post', :object => @post %>

**After**

    <%= render @post %>

Render partial with collection
=====================

**Before**

    <%= render :partial => 'post', :collection => @posts %>

**After**

    <%= render @posts %>

Render partial with local variables
========================

**Before**

    <%= render :partial => 'comments/comment', :locals => { :parent => post } %>

**After**

    <%= render 'comments/comment', :parent => post %>

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

view, partial
