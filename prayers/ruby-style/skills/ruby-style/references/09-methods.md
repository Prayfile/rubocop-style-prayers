## Methods

### Short Methods

Avoid methods longer than 10 LOC (lines of code).
Ideally, most methods will be shorter than 5 LOC.
Empty lines do not contribute to the relevant LOC.

### Top-Level Methods

Avoid top-level method definitions. Organize them in modules, classes or structs instead.

NOTE: It is fine to use top-level method definitions in scripts.

```ruby
# bad
def some_method; end

# good
class SomeClass
  def some_method; end
end
```

### No Single-line Methods

Avoid single-line methods.
Although they are somewhat popular in the wild, there are a few peculiarities about their definition syntax that make their use undesirable.
At any rate - there should be no more than one expression in a single-line method.

NOTE: Ruby 3 introduced an alternative syntax for single-line method definitions, that's discussed in the next section
of the guide.

```ruby
# bad
def too_much; something; something_else; end

# okish - notice that the first ; is required
def no_braces_method; body end

# okish - notice that the second ; is optional
def no_braces_method; body; end

# okish - valid syntax, but no ; makes it kind of hard to read
def some_method() body end

# good
def some_method
  body
end
```

One exception to the rule are empty-body methods.

```ruby
# good
def no_op; end
```

### Endless Methods

Only use Ruby 3.0's endless method definitions with a single line
body.  Ideally, such method definitions should be both simple (a
single expression) and free of side effects.

NOTE: It's important to understand that this guideline doesn't
contradict the previous one. We still caution against the use of
single-line method definitions, but if such methods are to be used,
prefer endless methods.

```ruby
# bad
def fib(x) = if x < 2
  x
else
  fib(x - 1) + fib(x - 2)
end

# good
def the_answer = 42
def get_x = @x
def square(x) = x * x

# Not (so) good: has side effect
def set_x(x) = (@x = x)
def print_foo = puts("foo")
```

### Ambiguous Endless Method Definitions

Keywords with lower precedence than `=` can appear ambiguous when used after an endless method definition. This includes `and`, `or`, and the modifier forms of `if`, `unless`, `while`, and `until`. In these cases, the code may appear to include these keywords as part of the method body, but instead they actually modify the method definition itself.

In these cases, prefer using a normal method over an endless method.

```ruby
# bad
def foo = true if bar

# good - using a non-endless method is more explicit
def foo
  true
end if bar

# ok - method body is explicit
def foo = (true if bar)

# ok - method definition is explicit
(def foo = true) if bar
```

### Double Colons

Use `::` only to reference constants (this includes classes and modules) and constructors (like `Array()` or `Nokogiri::HTML()`).
Do not use `::` for regular method calls.

```ruby
# bad
SomeClass::some_method
some_object::some_method

# good
SomeClass.some_method
some_object.some_method
SomeModule::SomeClass::SOME_CONST
SomeModule::SomeClass()
```

### Colon Method Definition

Do not use `::` to define class methods.

```ruby
# bad
class Foo
  def self::some_method
  end
end

# good
class Foo
  def self.some_method
  end
end
```

### Method Definition Parentheses

Use `def` with parentheses when there are parameters.
Omit the parentheses when the method doesn't accept any parameters.

```ruby
# bad
def some_method()
  # body omitted
end

# good
def some_method
  # body omitted
end

# bad
def some_method_with_parameters param1, param2
  # body omitted
end

# good
def some_method_with_parameters(param1, param2)
  # body omitted
end
```

### Method Call Parentheses

Use parentheses around the arguments of method calls, especially if the first argument begins with an open parenthesis `(`, as in `f((3 ` 2) ` 1)`.

```ruby
# bad
x = Math.sin y
# good
x = Math.sin(y)

# bad
array.delete e
# good
array.delete(e)

# bad
temperance = Person.new 'Temperance', 30
# good
temperance = Person.new('Temperance', 30)
```

#### Method Call with No Arguments

Always omit parentheses for method calls with no arguments.

```ruby
# bad
Kernel.exit!()
2.even?()
fork()
'test'.upcase()

# good
Kernel.exit!
2.even?
fork
'test'.upcase
```

#### Methods That Have "keyword" Status in Ruby

Always omit parentheses for methods that have "keyword" status in Ruby.

NOTE: Unfortunately, it's not exactly clear _which_ methods have "keyword" status.
There is agreement that declarative methods have "keyword" status.
However, there's less agreement on which non-declarative methods, if any, have "keyword" status.

##### Non-Declarative Methods That Have "keyword" Status in Ruby

For non-declarative methods with "keyword" status (e.g., various `Kernel` instance methods), two styles are considered acceptable.
By far the most popular style is to omit parentheses.
Rationale: The code reads better, and method calls look more like keywords.
A less-popular style, but still acceptable, is to include parentheses.
Rationale: The methods have ordinary semantics, so why treat them differently, and it's easier to achieve a uniform style by not worrying about which methods have "keyword" status.
Whichever one you pick, apply it consistently.

```ruby
# good (most popular)
puts temperance.age
system 'ls'
exit 1

# also good (less popular)
puts(temperance.age)
system('ls')
exit(1)
```

#### Using `super` with Arguments

Always use parentheses when calling `super` with arguments:

```ruby
# bad
super name, age

# good
super(name, age)
```

IMPORTANT: When calling `super` without arguments, `super` and `super()` mean different things. Decide what is appropriate for your usage.

### Too Many Params

Avoid parameter lists longer than three or four parameters.

```ruby
# bad
def create_user(first_name, last_name, email, phone, address, age)
  # ...
end

# good
def create_user(first_name, last_name, email:, phone: nil, address: nil, age: nil)
  # ...
end
```

### Optional Arguments

Define optional arguments at the end of the list of arguments.
Ruby has some unexpected results when calling methods that have optional arguments at the front of the list.

```ruby
# bad
def some_method(a = 1, b = 2, c, d)
  puts "#{a}, #{b}, #{c}, #{d}"
end

some_method('w', 'x') # => '1, 2, w, x'
some_method('w', 'x', 'y') # => 'w, 2, x, y'
some_method('w', 'x', 'y', 'z') # => 'w, x, y, z'

# good
def some_method(c, d, a = 1, b = 2)
  puts "#{a}, #{b}, #{c}, #{d}"
end

some_method('w', 'x') # => '1, 2, w, x'
some_method('w', 'x', 'y') # => 'y, 2, w, x'
some_method('w', 'x', 'y', 'z') # => 'y, z, w, x'
```

### Keyword Arguments Order

Put required keyword arguments before optional keyword arguments. Otherwise, it's much harder to spot optional keyword arguments there, if they're hidden somewhere in the middle.

```ruby
# bad
def some_method(foo: false, bar:, baz: 10)
  # body omitted
end

# good
def some_method(bar:, foo: false, baz: 10)
  # body omitted
end
```

### Boolean Keyword Arguments

Use keyword arguments when passing a boolean argument to a method.

```ruby
# bad
def some_method(bar = false)
  puts bar
end

# bad - common hack before keyword args were introduced
def some_method(options = {})
  bar = options.fetch(:bar, false)
  puts bar
end

# good
def some_method(bar: false)
  puts bar
end

some_method            # => false
some_method(bar: true) # => true
```

### Keyword Arguments vs Optional Arguments

Prefer keyword arguments over optional arguments.

```ruby
# bad
def some_method(a, b = 5, c = 1)
  # body omitted
end

# good
def some_method(a, b: 5, c: 1)
  # body omitted
end
```

### Keyword Arguments vs Option Hashes

Use keyword arguments instead of option hashes.

```ruby
# bad
def some_method(options = {})
  bar = options.fetch(:bar, false)
  puts bar
end

# good
def some_method(bar: false)
  puts bar
end
```

### Merging Keyword Arguments

When passing an existing hash as keyword arguments, add additional arguments directly rather than using `merge`.

```ruby
# bad
some_method(**opts.merge(foo: true))

# good
some_method(**opts, foo: true)
```

### Arguments Forwarding

Use Ruby 2.7's arguments forwarding.

```ruby
# bad
def some_method(*args, &block)
  other_method(*args, &block)
end

# bad
def some_method(*args, **kwargs, &block)
  other_method(*args, **kwargs, &block)
end

# bad
# Please note that it can cause unexpected incompatible behavior
# because `...` forwards block also.
# https://github.com/rubocop/rubocop/issues/7549
def some_method(*args)
  other_method(*args)
end

# good
def some_method(...)
  other_method(...)
end
```

### Block Forwarding

Use Ruby 3.1's anonymous block forwarding.

In most cases, block argument is given name similar to `&block` or `&proc`. Their names have no information and `&` will be sufficient for syntactic meaning.

```ruby
# bad
def some_method(&block)
  other_method(&block)
end

# good
def some_method(&)
  other_method(&)
end
```

### Private Global Methods

If you really need "global" methods, add them to Kernel and make them private.

```ruby
# bad
def global_helper
  # ...
end

# good
module Kernel
  private

  def global_helper
    # ...
  end
end
```

