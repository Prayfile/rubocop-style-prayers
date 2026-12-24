## Metaprogramming

### No Needless Metaprogramming

Avoid needless metaprogramming.

```ruby
# bad
class Person
  %i[name age email].each do |attr|
    define_method(attr) { instance_variable_get("@#{attr}") }
  end
end

# good
class Person
  attr_reader :name, :age, :email
end
```

### No Monkey Patching

Do not mess around in core classes when writing libraries (do not monkey-patch them).

```ruby
# bad
class String
  def to_hierarchical_date
    split('-').map(&:to_i)
  end
end

# good - use refinements instead
module DateParsing
  refine String do
    def to_hierarchical_date
      split('-').map(&:to_i)
    end
  end
end
```

### Block `class_eval`

The block form of `class_eval` is preferable to the string-interpolated form.

#### Supply Location

When you use the string-interpolated form, always supply ``__FILE__`` and ``__LINE__``, so that your backtraces make sense:

```ruby
class_eval 'def use_relative_model_naming?; true; end', __FILE__, __LINE__
```

#### `define_method`

`define_method` is preferable to `class_eval { def ... }`

### `eval` Comment Docs

When using `class_eval` (or other `eval`) with string interpolation, add a comment block showing its appearance if interpolated (a practice used in Rails code):

```ruby
# from activesupport/lib/active_support/core_ext/string/output_safety.rb
UNSAFE_STRING_METHODS.each do |unsafe_method|
  if 'String'.respond_to?(unsafe_method)
    class_eval <<-EOT, __FILE__, __LINE__ + 1
      def #{unsafe_method}(*params, &block)       # def capitalize(*params, &block)
        to_str.#{unsafe_method}(*params, &block)  #   to_str.capitalize(*params, &block)
      end                                         # end

      def #{unsafe_method}!(*params)              # def capitalize!(*params)
        @dirty = true                             #   @dirty = true
        super                                     #   super
      end                                         # end
    EOT
  end
end
```

### No `method_missing`

Avoid using `method_missing` for metaprogramming because backtraces become messy, the behavior is not listed in `#methods`, and misspelled method calls might silently work, e.g. `nukes.luanch_state = false`.
Consider using delegation, proxy, or `define_method` instead.
If you must use `method_missing`:

 * Be sure to also define `respond_to_missing?`
  Only catch methods with a well-defined prefix, such as `find_by_`--make your code as assertive as possible.
 * Call `super` at the end of your statement
 * Delegate to assertive, non-magical methods:

```ruby
# bad
def method_missing(meth, *params, &block)
  if /^find_by_(?<prop>.*)/ =~ meth
    # ... lots of code to do a find_by
  else
    super
  end
end

# good
def method_missing(meth, *params, &block)
  if /^find_by_(?<prop>.*)/ =~ meth
    find_by(prop, *params, &block)
  else
    super
  end
end

# best of all, though, would be to define_method as each findable attribute is declared
```

### Prefer `public_send`

Prefer `public_send` over `send` so as not to circumvent `private`/`protected` visibility.

```ruby
# We have an ActiveModel Organization that includes concern Activatable
module Activatable
  extend ActiveSupport::Concern

  included do
    before_create :create_token
  end

  private

  def reset_token
    # some code
  end

  def create_token
    # some code
  end

  def activate!
    # some code
  end
end

class Organization < ActiveRecord::Base
  include Activatable
end

linux_organization = Organization.find(...)

# bad - violates privacy
linux_organization.send(:reset_token)
# good - should throw an exception
linux_organization.public_send(:reset_token)
```

### Prefer `+__send__+`

Prefer ``__send__`` over `send`, as `send` may overlap with existing methods.

```ruby
require 'socket'

u1 = UDPSocket.new
u1.bind('127.0.0.1', 4913)
u2 = UDPSocket.new
u2.connect('127.0.0.1', 4913)

# bad - Won't send a message to the receiver object. Instead it will send a message via UDP socket.
u2.send :sleep, 0
# good - Will actually send a message to the receiver object.
u2.__send__ ...
```

