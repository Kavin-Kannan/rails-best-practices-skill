# Remove Trailing Whitespace

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/12/02/remove-trailing-whitespace/)

**Original Article Date**: December 2, 2010

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself is a fact about code quality and community knowledge.

## Description

Remove trailing whitespace from your code. Configure your text editor or IDE to automatically remove trailing whitespace upon saving files. This maintains clean code and prevents unnecessary changes in version control.

## Why

- Keeps code clean and consistent
- Prevents unnecessary diff noise in version control
- Follows Rails style guide
- Makes code reviews easier
- Prevents potential issues with some tools

## Bad Example

```ruby
# Bad - has trailing whitespace
class User < ApplicationRecord
  validates :email, presence: true    
  validates :name, presence: true   
  
  def full_name
    "#{first_name} #{last_name}"   
  end
end
```

## Good Example

```ruby
# Good - no trailing whitespace
class User < ApplicationRecord
  validates :email, presence: true
  validates :name, presence: true

  def full_name
    "#{first_name} #{last_name}"
  end
end
```

## Configuration

### For VS Code / Cursor
Add to settings.json:
```json
{
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true
}
```

### For Vim
Add to .vimrc:
```vim
autocmd BufWritePre * :%s/\s\+$//e
```

### For Sublime Text
Add to Preferences > Settings:
```json
{
  "trim_trailing_white_space_on_save": true
}
```

## Related Practices

- Follow Rails conventions
- Maintain code quality
- Use consistent formatting

## Tags

code_quality, formatting, whitespace, maintenance

