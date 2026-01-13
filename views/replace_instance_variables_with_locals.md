# Replace Instance Variables with Local Variables in Partials

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/24/replace-instance-variable-with-local-variable/)

**Original Article Date**: July 24, 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails views and community knowledge.

## Description

Replace instance variables with local variables in partials. Pass local variables explicitly to partials instead of relying on instance variables. This makes partials more reusable, testable, and self-contained.

## Why

- Makes partials more reusable and independent
- Improves testability of partials
- Makes dependencies explicit
- Reduces coupling between controllers and views
- Makes code easier to understand and maintain

## Bad Example

```ruby
# Bad - using instance variables in partial
# app/views/posts/_post.html.erb
<div class="post">
  <h2><%= @post.title %></h2>
  <p><%= @post.body %></p>
  <span>By <%= @post.user.name %></span>
</div>

# app/views/posts/index.html.erb
<% @posts.each do |post| %>
  <%= render 'post' %>  # Relies on @post being set
<% end %>
```

## Good Example

```ruby
# Good - using local variables in partial
# app/views/posts/_post.html.erb
<div class="post">
  <h2><%= post.title %></h2>
  <p><%= post.body %></p>
  <span>By <%= post.user.name %></span>
</div>

# app/views/posts/index.html.erb
<% @posts.each do |post| %>
  <%= render partial: 'post', locals: { post: post } %>
<% end %>

# Or using the shorthand
<% @posts.each do |post| %>
  <%= render 'post', post: post %>
<% end %>

# Can also be used in different contexts
# app/views/users/show.html.erb
<%= render partial: 'posts/post', locals: { post: @user.latest_post } %>
```

## Related Practices

- Keep controllers thin
- Follow DRY principle
- Use partials effectively

## Tags

view, partial, local_variables, rails

