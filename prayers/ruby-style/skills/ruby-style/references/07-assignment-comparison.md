## Assignment & Comparison

### Parallel Assignment

Avoid the use of parallel assignment for defining variables.
Parallel assignment is allowed when it is the return of a method call (e.g. `Hash#values_at`), used with the splat operator, or when used to swap variable assignment.
Parallel assignment is less readable than separate assignment.

```ruby
# bad
a, b, c, d = 'foo', 'bar', 'baz', 'foobar'

# good
a = 'foo'
b = 'bar'
c = 'baz'
d = 'foobar'

# good - swapping variable assignment
# Swapping variable assignment is a special case because it will allow you to
# swap the values that are assigned to each variable.
a = 'foo'
b = 'bar'

a, b = b, a
puts a # => 'bar'
puts b # => 'foo'

# good - method return
def multi_return
  [1, 2]
end

first, second = multi_return

# good - use with splat
first, *list = [1, 2, 3, 4] # first => 1, list => [2, 3, 4]

hello_array = *'Hello' # => ["Hello"]

a = *(1..3) # => [1, 2, 3]
```

### Values Swapping

Use parallel assignment when swapping 2 values.

```ruby
# bad
tmp = x
x = y
y = tmp

# good
x, y = y, x
```

### Dealing with Trailing Underscore Variables in Destructuring Assignment

Avoid the use of unnecessary trailing underscore variables during
parallel assignment. Named underscore variables are to be preferred over
underscore variables because of the context that they provide.
Trailing underscore variables are necessary when there is a splat variable
defined on the left side of the assignment, and the splat variable is
not an underscore.

```ruby
# bad
foo = 'one,two,three,four,five'
# Unnecessary assignment that does not provide useful information
first, second, _ = foo.split(',')
first, _, _ = foo.split(',')
first, *_ = foo.split(',')

# good
foo = 'one,two,three,four,five'
# The underscores are needed to show that you want all elements
# except for the last number of underscore elements
*beginning, _ = foo.split(',')
*beginning, something, _ = foo.split(',')

a, = foo.split(',')
a, b, = foo.split(',')
# Unnecessary assignment to an unused variable, but the assignment
# provides us with useful information.
first, _second = foo.split(',')
first, _second, = foo.split(',')
first, *_ending = foo.split(',')
```

### Self-assignment

Use shorthand self assignment operators whenever applicable.

```ruby
# bad
x = x + y
x = x * y
x = x**y
x = x / y
x = x || y
x = x && y

# good
x += y
x *= y
x **= y
x /= y
x ||= y
x &&= y
```

### Conditional Variable Initialization Shorthand

Use `||=` to initialize variables only if they're not already initialized.

```ruby
# bad
name = name ? name : 'Bozhidar'

# bad
name = 'Bozhidar' unless name

# good - set name to 'Bozhidar', only if it's nil or false
name ||= 'Bozhidar'
```

[WARNING]
Don't use `||=` to initialize boolean variables.
(Consider what would happen if the current value happened to be `false`.)

```ruby
# bad - would set enabled to true even if it was false
enabled ||= true

# good
enabled = true if enabled.nil?
```

### Existence Check Shorthand

Use `&&=` to preprocess variables that may or may not exist.
Using `&&=` will change the value only if it exists, removing the need to check its existence with `if`.

```ruby
# bad
if something
  something = something.downcase
end

# bad
something = something ? something.downcase : nil

# ok
something = something.downcase if something

# good
something = something && something.downcase

# better
something &&= something.downcase
```

### Identity Comparison

Prefer `equal?` over `==` when comparing `object_id`. `Object#equal?` is provided to compare objects for identity, and in contrast `Object#==` is provided for the purpose of doing value comparison.

```ruby
# bad
foo.object_id == bar.object_id

# good
foo.equal?(bar)
```

Similarly, prefer using `Hash#compare_by_identity` over using `object_id` for keys:

```ruby
# bad
hash = {}
hash[foo.object_id] = :bar
if hash.key?(baz.object_id) # ...

# good
hash = {}.compare_by_identity
hash[foo] = :bar
if hash.key?(baz) # ...
```

Note that `Set` also has `Set#compare_by_identity` available.

### Explicit Use of the Case Equality Operator

Avoid explicit use of the case equality operator `===`.
As its name implies it is meant to be used implicitly by `case` expressions and outside of them it yields some pretty confusing code.

```ruby
# bad
Array === something
(1..100) === 7
/something/ === some_string

# good
something.is_a?(Array)
(1..100).include?(7)
some_string.match?(/something/)
```

NOTE: With direct subclasses of `BasicObject`, using `is_a?` is not an option since `BasicObject` doesn't provide that method (it's defined in `Object`). In those
rare cases it's OK to use `===`.

### `is_a?` vs `kind_of?`

Prefer `is_a?` over `kind_of?`. The two methods are synonyms, but `is_a?` is the more commonly used name in the wild.

```ruby
# bad
something.kind_of?(Array)

# good
something.is_a?(Array)
```

### `is_a?` vs `instance_of?`

Prefer `is_a?` over `instance_of?`.

While the two methods are similar, `is_a?` will consider the whole inheritance
chain (superclasses and included modules), which is what you normally would want
to do. `instance_of?`, on the other hand, only returns `true` if an object is an
instance of that exact class you're checking for, not a subclass.

```ruby
# bad
something.instance_of?(Array)

# good
something.is_a?(Array)
```

### `instance_of?` vs class comparison

Use `Object#instance_of?` instead of class comparison for equality.

```ruby
# bad
var.class == Date
var.class.equal?(Date)
var.class.eql?(Date)
var.class.name == 'Date'

# good
var.instance_of?(Date)
```

### `==` vs `eql?`

Do not use `eql?` when using `==` will do.
The stricter comparison semantics provided by `eql?` are rarely needed in practice.

```ruby
# bad - eql? is the same as == for strings
'ruby'.eql? some_str

# good
'ruby' == some_str
1.0.eql? x # eql? makes sense here if want to differentiate between Integer and Float 1
```

