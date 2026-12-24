## Magic Comments

### Magic Comments First

Place magic comments above all code and documentation in a file (except shebangs, which are discussed next).

```ruby
# bad
# Some documentation about Person

# frozen_string_literal: true
class Person
end

# good
# frozen_string_literal: true

# Some documentation about Person
class Person
end
```

### Below Shebang

Place magic comments below shebangs when they are present in a file.

```ruby
# bad
# frozen_string_literal: true
#!/usr/bin/env ruby

App.parse(ARGV)

# good
#!/usr/bin/env ruby
# frozen_string_literal: true

App.parse(ARGV)
```

### One Magic Comment per Line

Use one magic comment per line if you need multiple.

```ruby
# bad
# -*- frozen_string_literal: true; encoding: ascii-8bit -*-

# good
# frozen_string_literal: true
# encoding: ascii-8bit
```

### Separate Magic Comments from Code

Separate magic comments from code and documentation with a blank line.

```ruby
# bad
# frozen_string_literal: true
# Some documentation for Person
class Person
  # Some code
end

# good
# frozen_string_literal: true

# Some documentation for Person
class Person
  # Some code
end
```

