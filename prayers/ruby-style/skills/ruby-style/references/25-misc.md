## Misc

### No Flip-flops

Avoid the use of flip-flop operators.

### No non-`nil` Checks

Don't do explicit non-`nil` checks unless you're dealing with boolean values.

```ruby
# bad
do_something if !something.nil?
do_something if something != nil

# good
do_something if something

# good - dealing with a boolean
def value_set?
  !@some_boolean.nil?
end
```

### Global Input/Output Streams

Use `$stdout/$stderr/$stdin` instead of `STDOUT/STDERR/STDIN`.
`STDOUT/STDERR/STDIN` are constants, and while you can actually reassign (possibly to redirect some stream) constants in Ruby, you'll get an interpreter warning if you do so.

```ruby
# bad
STDOUT.puts('hello')

hash = { out: STDOUT, key: value }

def m(out = STDOUT)
  out.puts('hello')
end

# good
$stdout.puts('hello')

hash = { out: $stdout, key: value }

def m(out = $stdout)
  out.puts('hello')
end
```

NOTE: The only valid use-case for the stream constants is obtaining references to the original streams (assuming you've redirected some of the global vars).

### Warn

Use `warn` instead of `$stderr.puts`.
Apart from being more concise and clear, `warn` allows you to suppress warnings if you need to (by setting the warn level to 0 via `-W0`).

```ruby
# bad
$stderr.puts 'This is a warning!'

# good
warn 'This is a warning!'
```

### `Array#join`

Prefer the use of `Array#join` over the fairly cryptic `Array#*` with a string argument.

```ruby
# bad
%w[one two three] * ', '
# => 'one, two, three'

# good
%w[one two three].join(', ')
# => 'one, two, three'
```

### Array Coercion

Use `Array()` instead of explicit `Array` check or `[*var]`, when dealing with a variable you want to treat as an Array, but you're not certain it's an array.

```ruby
# bad
paths = [paths] unless paths.is_a?(Array)
paths.each { |path| do_something(path) }

# bad (always creates a new Array instance)
[*paths].each { |path| do_something(path) }

# good (and a bit more readable)
Array(paths).each { |path| do_something(path) }
```

### Ranges or `between`

Use ranges or `Comparable#between?` instead of complex comparison logic when possible.

```ruby
# bad
do_something if x >= 1000 && x <= 2000

# good
do_something if (1000..2000).include?(x)

# good
do_something if x.between?(1000, 2000)
```

### Predicate Methods

Prefer the use of predicate methods to explicit comparisons with `==`.
Numeric comparisons are OK.

```ruby
# bad
if x % 2 == 0
end

if x % 2 == 1
end

if x == nil
end

# good
if x.even?
end

if x.odd?
end

if x.nil?
end

if x.zero?
end

if x == 0
end
```

### Bitwise Predicate Methods

Prefer bitwise predicate methods over direct comparison operations.

```ruby
# bad - checks any set bits
(variable & flags).positive?

# good
variable.anybits?(flags)

# bad - checks all set bits
(variable & flags) == flags

# good
variable.allbits?(flags)

# bad - checks no set bits
(variable & flags).zero?
(variable & flags) == 0

# good
variable.nobits?(flags)
```

### No Cryptic Perlisms

Avoid using Perl-style special variables (like `$:`, `$;`, etc).
They are quite cryptic and their use in anything but one-liner scripts is discouraged.

```ruby
# bad
$:.unshift File.dirname(__FILE__)

# good
$LOAD_PATH.unshift File.dirname(__FILE__)
```

Use the human-friendly aliases provided by the `English` library if required.

```ruby
# bad
print $', $$

# good
require 'English'
print $POSTMATCH, $PID
```

### Use `require_relative` whenever possible

For all your internal dependencies, you should use `require_relative`.
Use of `require` should be reserved for external dependencies

```ruby
# bad
require 'set'
require 'my_gem/spec/helper'
require 'my_gem/lib/something'

# good
require 'set'
require_relative 'helper'
require_relative '../lib/something'
```

This way is more expressive (making clear which dependency is internal or not) and more efficient (as `require_relative` doesn't have to try all of `$LOAD_PATH` contrary to `require`).

### Always Warn

Write `ruby -w` safe code.

### No Optional Hash Params

Avoid hashes as optional parameters.
Does the method do too much? (Object initializers are exceptions for this rule).

```ruby
# bad
def send_email(subject, opts = {})
  to = opts[:to]
  cc = opts[:cc]
  # ...
end

# good
def send_email(subject, to:, cc: nil)
  # ...
end
```

### Instance Vars

Use module instance variables instead of global variables.

```ruby
# bad
$foo_bar = 1

# good
module Foo
  class << self
    attr_accessor :bar
  end
end

Foo.bar = 1
```

### `OptionParser`

Use `OptionParser` for parsing complex command line options and `ruby -s` for trivial command line options.

### No Param Mutations

Do not mutate parameters unless that is the purpose of the method.

```ruby
# bad
def clean(users)
  users.reject!(&:disabled?)
  users
end

# good
def clean(users)
  users.reject(&:disabled?)
end
```

### Three is the Number Thou Shalt Count

Avoid more than three levels of block nesting.

```ruby
# bad
def process(items)
  items.each do |item|
    item.widgets.each do |widget|
      widget.parts.each do |part|
        part.update!
      end
    end
  end
end

# good
def process(items)
  items.each do |item|
    process_widgets(item.widgets)
  end
end

def process_widgets(widgets)
  widgets.each do |widget|
    widget.parts.each(&:update!)
  end
end
```

### Functional Code

Code in a functional way, avoiding mutation when that makes sense.

```ruby
a = []; [1, 2, 3].each { |i| a << i * 2 }   # bad
a = [1, 2, 3].map { |i| i * 2 }             # good

a = {}; [1, 2, 3].each { |i| a[i] = i * 17 }                # bad
a = [1, 2, 3].reduce({}) { |h, i| h[i] = i * 17; h }        # good
a = [1, 2, 3].each_with_object({}) { |i, h| h[i] = i * 17 } # good
```

### No explicit `.rb` to `require`

Omit the `.rb` extension for filename passed to `require` and `require_relative`.

NOTE: If the extension is omitted, Ruby tries adding '.rb', '.so', and so on to the name
until found. If the file named cannot be found, a `LoadError` will be raised.
There is an edge case where `foo.so` file is loaded instead of a `LoadError`
if `foo.so` file exists when `require 'foo.rb'` will be changed to `require 'foo'`,
but that seems harmless.

```ruby
# bad
require 'foo.rb'
require_relative '../foo.rb'

# good
require 'foo'
require 'foo.so'
require_relative '../foo'
require_relative '../foo.so'
```

### Avoid `tap`

The method `tap` can be helpful for debugging purposes but should not be left in production code.
```ruby
# bad
Config.new(hash, path).tap do |config|
  config.check if check
end

# good
config = Config.new(hash, path)
config.check if check
config
```

This is simpler and more efficient.

