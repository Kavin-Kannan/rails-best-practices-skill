# Simplify render in controllers

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/12/12/simplify-render-in-controllers/)

**Original Article Date**: 12 Dec 2010

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

Rendering an Action's View
---------------------------------------

**Before**

    render :action => :edit
    render :action => 'edit'

**After**

    render :edit
    render 'edit'

Rendering an Action’s Template from Another Controller
---------------------------------------------------------------------------------

**Before**

    render :template => 'books/edit'

**After**

    render 'books/edit'

Rendering an Arbitrary File
--------------------------------------

**Before**

    render :file => '/path/to/rails/app/views/books/edit'

**After**

    render '/path/to/rails/app/views/books/edit'

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

controller
