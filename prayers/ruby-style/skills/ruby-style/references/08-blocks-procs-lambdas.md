## Blocks, Procs & Lambdas

### Proc Application Shorthand

Use the Proc call shorthand when the called method is the only operation of a block.

```ruby
# bad
names.map { |name| name.upcase }

# good
names.map(&:upcase)
```

### Single-line Blocks Delimiters

Prefer `{...}` over `do...end` for single-line blocks.
Avoid using `{...}` for multi-line blocks (multi-line chaining is always ugly).
Always use `do...end` for "control flow" and "method definitions" (e.g. in Rakefiles and certain DSLs).
Avoid `do...end` when chaining.

```ruby
names = %w[Bozhidar Filipp Sarah]

# bad
names.each do |name|
  puts name
end

# good
names.each { |name| puts name }

# bad
names.select do |name|
  name.start_with?('S')
end.map { |name| name.upcase }

# good
names.select { |name| name.start_with?('S') }.map(&:upcase)
```

Some will argue that multi-line chaining would look OK with the use of {...}, but they should ask themselves - is this code really readable and can the blocks' contents be extracted into nifty methods?

### Single-line `do`...`end` block

Use multi-line `do`...`end` block instead of single-line `do`...`end` block.

```ruby
# bad
foo do |arg| bar(arg) end

# good
foo do |arg|
  bar(arg)
end

# bad
->(arg) do bar(arg) end

# good
->(arg) { bar(arg) }
```

### Explicit Block Argument

Consider using explicit block argument to avoid writing block literal that just passes its arguments to another block.

```ruby
require 'tempfile'

# bad
def with_tmp_dir
  Dir.mktmpdir do |tmp_dir|
    Dir.chdir(tmp_dir) { |dir| yield dir }  # block just passes arguments
  end
end

# good
def with_tmp_dir(&block)
  Dir.mktmpdir do |tmp_dir|
    Dir.chdir(tmp_dir, &block)
  end
end

with_tmp_dir do |dir|
  puts "dir is accessible as a parameter and pwd is set: #{dir}"
end
```

### Trailing Comma in Block Parameters

Avoid comma after the last parameter in a block, except in cases where only a single argument is present and its removal would affect functionality (for instance, array destructuring).

```ruby
# bad - easier to move/add/remove parameters, but still not preferred
[[1, 2, 3], [4, 5, 6]].each do |a, b, c,|
  a + b + c
end

# good
[[1, 2, 3], [4, 5, 6]].each do |a, b, c|
  a + b + c
end

# bad
[[1, 2, 3], [4, 5, 6]].each { |a, b, c,| a + b + c }

# good
[[1, 2, 3], [4, 5, 6]].each { |a, b, c| a + b + c }

# good - this comma is meaningful for array destructuring
[[1, 2, 3], [4, 5, 6]].map { |a,| a }
```

### Nested Method Definitions

Do not use nested method definitions, use lambda instead.
Nested method definitions actually produce methods in the same scope (e.g. class) as the outer method.
Furthermore, the "nested method" will be redefined every time the method containing its definition is called.

```ruby
# bad
def foo(x)
  def bar(y)
    # body omitted
  end

  bar(x)
end

# good - the same as the previous, but no bar redefinition on every foo call
def bar(y)
  # body omitted
end

def foo(x)
  bar(x)
end

# also good
def foo(x)
  bar = ->(y) { ... }
  bar.call(x)
end
```

### Multi-line Lambda Definition

Use the new lambda literal syntax for single-line body blocks.
Use the `lambda` method for multi-line blocks.

```ruby
# bad
l = lambda { |a, b| a + b }
l.call(1, 2)

# correct, but looks extremely awkward
l = ->(a, b) do
  tmp = a * 7
  tmp * b / 50
end

# good
l = ->(a, b) { a + b }
l.call(1, 2)

l = lambda do |a, b|
  tmp = a * 7
  tmp * b / 50
end
```

### Stabby Lambda Definition with Parameters

Don't omit the parameter parentheses when defining a stabby lambda with parameters.

```ruby
# bad
l = ->x, y { something(x, y) }

# good
l = ->(x, y) { something(x, y) }
```

### Stabby Lambda Definition without Parameters

Omit the parameter parentheses when defining a stabby lambda with no parameters.

```ruby
# bad
l = ->() { something }

# good
l = -> { something }
```

### `proc` vs `Proc.new`

Prefer `proc` over `Proc.new`.

```ruby
# bad
p = Proc.new { |n| puts n }

# good
p = proc { |n| puts n }
```

### Proc Call

Prefer `proc.call()` over `proc[]` or `proc.()` for both lambdas and procs.

```ruby
# bad - looks similar to Enumeration access
l = ->(v) { puts v }
l[1]

# bad - most compact form, but might be confusing for newcomers to Ruby
l = ->(v) { puts v }
l.(1)

# good - a bit verbose, but crystal clear
l = ->(v) { puts v }
l.call(1)
```

