# Use STI and Polymorphic Models for Multiple Uploads

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/08/18/use-sti-and-polymorphic-model-for-multiple-uploads/)

**Original Article Date**: August 18, 2010

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about Rails ActiveRecord patterns and community knowledge.

## Description

Use Single Table Inheritance (STI) and polymorphic models for handling multiple upload types efficiently. This approach promotes code reuse and simplifies the management of different asset types without creating separate tables for each type.

## Why

- Reduces code duplication
- Simplifies asset management
- Promotes code reuse
- Makes it easier to add new upload types
- Follows Rails conventions for handling similar but different models

## Bad Example

```ruby
# Bad - separate models for each upload type
class UserAvatar < ApplicationRecord
  belongs_to :user
  has_attached_file :image
end

class PostImage < ApplicationRecord
  belongs_to :post
  has_attached_file :image
end

class DocumentFile < ApplicationRecord
  belongs_to :document
  has_attached_file :file
end
```

## Good Example

```ruby
# Good - use polymorphic association
class Asset < ApplicationRecord
  belongs_to :attachable, polymorphic: true
  has_attached_file :file
  
  # Use STI for different asset types
end

class ImageAsset < Asset
  # Image-specific logic
  validates_attachment_content_type :file, content_type: /\Aimage\/.*\z/
end

class DocumentAsset < Asset
  # Document-specific logic
  validates_attachment_content_type :file, content_type: ['application/pdf']
end

# Usage
class User < ApplicationRecord
  has_many :assets, as: :attachable
end

class Post < ApplicationRecord
  has_many :assets, as: :attachable
end

# Create assets
user.assets.create(file: image_file, type: 'ImageAsset')
post.assets.create(file: pdf_file, type: 'DocumentAsset')
```

## Related Practices

- Use namespaced models
- Follow DRY principle
- Move model logic into the model

## Tags

model, sti, polymorphic, associations, uploads

