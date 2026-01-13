# Use Namespaced Models

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2011/05/31/namespaced-models/)

**Original Article Date**: May 31, 2011

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails code organization and community knowledge.

## Description

Use namespaced models to organize models into logical groups. This helps manage large codebases more effectively by grouping related models together and avoiding naming conflicts.

## Why

- Organizes large codebases better
- Avoids naming conflicts
- Groups related models together
- Makes code more maintainable
- Follows Rails conventions for namespacing

## Bad Example

```ruby
# Bad - flat structure, potential naming conflicts
# app/models/user.rb
class User < ApplicationRecord
end

# app/models/admin_user.rb
class AdminUser < ApplicationRecord
end

# app/models/guest_user.rb
class GuestUser < ApplicationRecord
end

# app/models/blog_post.rb
class BlogPost < ApplicationRecord
end

# app/models/forum_post.rb
class ForumPost < ApplicationRecord
end
```

## Good Example

```ruby
# Good - namespaced models
# app/models/admin/user.rb
module Admin
  class User < ApplicationRecord
  end
end

# app/models/guest/user.rb
module Guest
  class User < ApplicationRecord
  end
end

# app/models/blog/post.rb
module Blog
  class Post < ApplicationRecord
  end
end

# app/models/forum/post.rb
module Forum
  class Post < ApplicationRecord
  end
end

# Usage
Admin::User.create(...)
Blog::Post.all
```

## Related Practices

- Follow Rails conventions
- Organize code effectively
- Use single responsibility principle

## Tags

code_organization, namespaces, models, rails

