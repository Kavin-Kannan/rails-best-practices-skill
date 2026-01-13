# Avoid time_ago_in_words (Use Client-Side JavaScript)

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2012/02/10/not-use-time_ago_in_words/)

**Original Article Date**: February 10, 2012

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails view helpers and performance.

## Description

Instead of calculating time differences on the server side using `time_ago_in_words`, pass the timestamp to the client and use JavaScript libraries like `timeago` to display relative times. This offloads processing to the client and improves caching efficiency.

## Why

- Improves caching efficiency (timestamps don't change)
- Reduces server-side processing
- Provides better user experience with live updates
- Makes pages more cacheable
- Offloads work to the client

## Bad Example

```ruby
# Bad - server-side calculation
# app/views/posts/_post.html.erb
<div class="post">
  <h2><%= post.title %></h2>
  <p>Posted <%= time_ago_in_words(post.created_at) %> ago</p>
</div>

# This recalculates on every page load and breaks caching
```

## Good Example

```ruby
# Good - client-side calculation
# app/views/posts/_post.html.erb
<div class="post">
  <h2><%= post.title %></h2>
  <p>Posted <time class="timeago" datetime="<%= post.created_at.iso8601 %>"><%= post.created_at %></time></p>
</div>

# In your JavaScript (using timeago.js library)
# app/assets/javascripts/application.js
document.addEventListener('DOMContentLoaded', function() {
  timeago.render(document.querySelectorAll('.timeago'));
});

# Or with jQuery
$(document).ready(function() {
  $('.timeago').timeago();
});
```

## Related Practices

- Use Time.zone.now instead of Time.now
- Optimize view rendering
- Improve caching strategies

## Tags

timezone, view, performance, caching, javascript

