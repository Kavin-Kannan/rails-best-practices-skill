# Don't modify the params hash

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2013/09/18/don-t-modify-the-params-hash/)

**Original Article Date**: 18 Sep 2013

**Original Author**: David Davis

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

def search
       params.except!(:action, :controller)
       @search = User.search(params)
       render "search"
     end

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

```ruby
Don't modify the params hash.

     def search
       params.except!(:action, :controller)
       @search = User.search(params)
       render "search"
     end

Supposing someone later would add code to the end of this action that needed params[:action] or params[:controller], they would have to refactor your code.
```

## Good Example

```ruby
Instead copy the params hash.

    def search
       filter = params.except(:action, :controller)
       @search = User.search(filter)
       render "search"
    end

Better yet, create a separate params method like you would with strong_parameters. If you know the keys:

    def search
      @search = User.search(search_params)
      render "search"
    end

    private

    def search_params
      # params.except(:action, :controller)
      params.permit(:user_id, :name)
    end
```

## Related Practices

[Related practices - to be identified]

## Tags

controller, params
