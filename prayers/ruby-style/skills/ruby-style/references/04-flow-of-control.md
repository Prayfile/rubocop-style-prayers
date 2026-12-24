## Flow of Control

### `for` Loops

Do not use `for`, unless you know exactly why.
Most of the time iterators should be used instead.
`for` is implemented in terms of `each` (so you're adding a level of indirection), but with a twist - `for` doesn't introduce a new scope (unlike `each`) and variables defined in its block will be visible outside it.

```ruby
arr = [1, 2, 3]

# bad
for elem in arr do
  puts elem
end

# note that elem is accessible outside of the for loop
elem # => 3

# good
arr.each { |elem| puts elem }

# elem is not accessible outside each block
elem # => NameError: undefined local variable or method `elem'
```

### `then` in Multi-line Expression

Do not use `then` for multi-line `if`/`unless`/`when`/`in`.

```ruby
# bad
if some_condition then
  # body omitted
end

# bad
case foo
when bar then
  # body omitted
end

# bad
case expression
in pattern then
  # body omitted
end

# good
if some_condition
  # body omitted
end

# good
case foo
when bar
  # body omitted
end

# good
case expression
in pattern
  # body omitted
end
```

### Condition Placement

Always put the condition on the same line as the `if`/`unless` in a multi-line conditional.

```ruby
# bad
if
  some_condition
  do_something
  do_something_else
end

# good
if some_condition
  do_something
  do_something_else
end
```

### Ternary Operator vs `if`

Prefer the ternary operator(`?:`) over `if/then/else/end` constructs.
It's more common and obviously more concise.

```ruby
# bad
result = if some_condition then something else something_else end

# good
result = some_condition ? something : something_else
```

### Nested Ternary Operators

Use one expression per branch in a ternary operator.
This also means that ternary operators must not be nested.
Prefer `if/else` constructs in these cases.

```ruby
# bad
some_condition ? (nested_condition ? nested_something : nested_something_else) : something_else

# good
if some_condition
  nested_condition ? nested_something : nested_something_else
else
  something_else
end
```

### Semicolon in `if`

Do not use `if x; ...`. Use the ternary operator instead.

```ruby
# bad
result = if some_condition; something else something_else end

# good
result = some_condition ? something : something_else
```

### `case` vs `if-else`

Prefer `case` over `if-elsif` when compared value is the same in each clause.

```ruby
# bad
if status == :active
  perform_action
elsif status == :inactive || status == :hibernating
  check_timeout
else
  final_action
end

# good
case status
when :active
  perform_action
when :inactive, :hibernating
  check_timeout
else
  final_action
end
```

### Returning Result from `if`/`case`

Leverage the fact that `if` and `case` are expressions which return a result.

```ruby
# bad
if condition
  result = x
else
  result = y
end

# good
result =
  if condition
    x
  else
    y
  end
```

### One-line Cases

Use `when x then ...` for one-line cases.

```ruby
# bad
case year
when 1850..1889
  'Blues'
when 1890..1909
  'Ragtime'
when 1910..1929
  'New Orleans Jazz'
when 1930..1939
  'Swing'
when 1940..1950
  'Bebop'
else
  'Jazz'
end

# good
case year
when 1850..1889 then 'Blues'
when 1890..1909 then 'Ragtime'
when 1910..1929 then 'New Orleans Jazz'
when 1930..1939 then 'Swing'
when 1940..1950 then 'Bebop'
else                  'Jazz'
end
```

NOTE: The alternative syntax `when x: ...` has been removed as of Ruby 1.9.

### Semicolon in `when`

Do not use `when x; ...`. See the previous rule.

```ruby
# bad
case year
when 1850..1889; 'Blues'
when 1890..1909; 'Ragtime'
else; 'Jazz'
end

# good
case year
when 1850..1889 then 'Blues'
when 1890..1909 then 'Ragtime'
else                  'Jazz'
end
```

### Semicolon in `in`

Do not use `in pattern; ...`. Use `in pattern then ...` for one-line `in` pattern branches.

```ruby
# bad
case expression
in pattern; do_something
end

# good
case expression
in pattern then do_something
end
```

### `!` vs `not`

Use `!` instead of `not`.

```ruby
# bad - parentheses are required because of op precedence
x = (not something)

# good
x = !something
```

### Double Negation

Avoid unnecessary uses of `!!`

`!!` converts a value to boolean, but you don't need this explicit conversion in the condition of a control expression; using it only obscures your intention.

Consider using it only when there is a valid reason to restrict the result `true` or `false`. Examples include outputting to a particular format or API like JSON, or as the return value of a `predicate?` method. In these cases, also consider doing a nil check instead: `!something.nil?`.

```ruby
# bad
x = 'test'
# obscure nil check
if !!x
  # body omitted
end

# good
x = 'test'
if x
  # body omitted
end

# good
def named?
  !name.nil?
end

# good
def banned?
  !!banned_until&.future?
end
```

### `and`/`or`

Do not use `and` and `or` in boolean context - `and` and `or` are control flow
operators and should be used as such. They have very low precedence, and can be
used as a short form of specifying flow sequences like "evaluate expression 1,
and only if it is not successful (returned `nil`), evaluate expression 2". This
is especially useful for raising errors or early return without breaking the
reading flow.

```ruby
# good: and/or for control flow
x = extract_arguments or raise ArgumentError, "Not enough arguments!"
user.suspended? and return :denied

# bad
# and/or in conditions (their precedence is low, might produce unexpected result)
if got_needed_arguments and arguments_valid
  # ...body omitted
end
# in logical expression calculation
ok = got_needed_arguments and arguments_valid

# good
# &&/|| in conditions
if got_needed_arguments && arguments_valid
  # ...body omitted
end
# in logical expression calculation
ok = got_needed_arguments && arguments_valid

# bad
# &&/|| for control flow (can lead to very surprising results)
x = extract_arguments || raise(ArgumentError, "Not enough arguments!")
```

Avoid several control flow operators in one expression, as that quickly
becomes confusing:

```ruby
# bad
# Did author mean conditional return because `#log` could result in `nil`?
# ...or was it just to have a smart one-liner?
x = extract_arguments and log("extracted") and return

# good
# If the intention was conditional return
x = extract_arguments
if x
  return if log("extracted")
end
# If the intention was just "log, then return"
x = extract_arguments
if x
  log("extracted")
  return
end
```

NOTE: Whether organizing control flow with `and` and `or` is a good idea has been a controversial topic in the community for a long time. But if you do, prefer these operators over `&&`/`||`. As the different operators are meant to have different semantics that makes it easier to reason whether you're dealing with a logical expression (that will get reduced to a boolean value) or with flow of control.

Why is using `and` and `or` as logical operators a bad idea?
Simply put - because they add some cognitive overhead, as they don't behave like similarly named logical operators in other languages.

First of all, `and` and `or` operators have lower precedence than the `=` operator, whereas the `&&` and `||` operators have higher precedence than the `=` operator, based on order of operations.

```ruby
foo = true and false # results in foo being equal to true. Equivalent to (foo = true) and false
bar = false or true  # results in bar being equal to false. Equivalent to (bar = false) or true
```

Also `&&` has higher precedence than `||`, whereas `and` and `or` have the same one. Funny enough, even though `and` and `or`
were inspired by Perl, they don't have different precedence in Perl.

```ruby
true or true and false # => false (it's effectively (true or true) and false)
true || true && false # => true (it's effectively true || (true && false)
false or true and false # => false (it's effectively (false or true) and false)
false || true && false # => false (it's effectively false || (true && false))
```

### Multi-line Ternary Operator

Avoid multi-line `?:` (the ternary operator); use `if`/`unless` instead.

```ruby
# bad
result = some_condition ?
  something :
  something_else

# good
result =
  if some_condition
    something
  else
    something_else
  end
```

### `if` as a Modifier

Prefer modifier `if`/`unless` usage when you have a single-line body.
Another good alternative is the usage of control flow `and`/`or`.

```ruby
# bad
if some_condition
  do_something
end

# good
do_something if some_condition

# another good option
some_condition and do_something
```

### Multi-line `if` Modifiers

Avoid modifier `if`/`unless` usage at the end of a non-trivial multi-line block.

```ruby
# bad
10.times do
  # multi-line body omitted
end if some_condition

# good
if some_condition
  10.times do
    # multi-line body omitted
  end
end
```

### Nested Modifiers

Avoid nested modifier `if`/`unless`/`while`/`until` usage.
Prefer `&&`/`||` if appropriate.

```ruby
# bad
do_something if other_condition if some_condition

# good
do_something if some_condition && other_condition
```

### `if` vs `unless`

Prefer `unless` over `if` for negative conditions (or control flow `||`).

```ruby
# bad
do_something if !some_condition

# bad
do_something if not some_condition

# good
do_something unless some_condition

# another good option
some_condition || do_something
```

### Using `else` with `unless`

Do not use `unless` with `else`.
Rewrite these with the positive case first.

```ruby
# bad
unless success?
  puts 'failure'
else
  puts 'success'
end

# good
if success?
  puts 'success'
else
  puts 'failure'
end
```

### Parentheses around Condition

Don't use parentheses around the condition of a control expression.

```ruby
# bad
if (x > 10)
  # body omitted
end

# good
if x > 10
  # body omitted
end
```

NOTE: There is an exception to this rule, namely <<safe-assignment-in-condition,safe assignment in condition>>.

### Multi-line `while do`

Do not use `while/until condition do` for multi-line `while/until`.

```ruby
# bad
while x > 5 do
  # body omitted
end

until x > 5 do
  # body omitted
end

# good
while x > 5
  # body omitted
end

until x > 5
  # body omitted
end
```

### `while` as a Modifier

Prefer modifier `while/until` usage when you have a single-line body.

```ruby
# bad
while some_condition
  do_something
end

# good
do_something while some_condition
```

### `while` vs `until`

Prefer `until` over `while` for negative conditions.

```ruby
# bad
do_something while !some_condition

# good
do_something until some_condition
```

### Infinite Loop

Use `Kernel#loop` instead of `while`/`until` when you need an infinite loop.

```ruby
# bad
while true
  do_something
end

until false
  do_something
end

# good
loop do
  do_something
end
```

### `loop` with `break`

Use `Kernel#loop` with `break` rather than `begin/end/until` or `begin/end/while` for post-loop tests.

```ruby
# bad
begin
  puts val
  val += 1
end while val < 0

# good
loop do
  puts val
  val += 1
  break unless val < 0
end
```

### Explicit `return`

Avoid `return` where not required for flow of control.

```ruby
# bad
def some_method(some_arr)
  return some_arr.size
end

# good
def some_method(some_arr)
  some_arr.size
end
```

### Explicit `self`

Avoid `self` where not required.
(It is only required when calling a `self` write accessor, methods named after reserved words, or overloadable operators.)

```ruby
# bad
def ready?
  if self.last_reviewed_at > self.last_updated_at
    self.worker.update(self.content, self.options)
    self.status = :in_progress
  end
  self.status == :verified
end

# good
def ready?
  if last_reviewed_at > last_updated_at
    worker.update(content, options)
    self.status = :in_progress
  end
  status == :verified
end
```

### Shadowing Methods

As a corollary, avoid shadowing methods with local variables unless they are both equivalent.

```ruby
class Foo
  attr_accessor :options

  # ok
  def initialize(options)
    self.options = options
    # both options and self.options are equivalent here
  end

  # bad
  def do_something(options = {})
    unless options[:when] == :later
      output(self.options[:message])
    end
  end

  # good
  def do_something(params = {})
    unless params[:when] == :later
      output(options[:message])
    end
  end
end
```

### Safe Assignment in Condition

Don't use the return value of `=` (an assignment) in conditional expressions unless the assignment is wrapped in parentheses.
This is a fairly popular idiom among Rubyists that's sometimes referred to as _safe assignment in condition_.

```ruby
# bad (+ a warning)
if v = array.grep(/foo/)
  do_something(v)
  # some code
end

# good (MRI would still complain, but RuboCop won't)
if (v = array.grep(/foo/))
  do_something(v)
  # some code
end

# good
v = array.grep(/foo/)
if v
  do_something(v)
  # some code
end
```

### `BEGIN` Blocks

Avoid the use of `BEGIN` blocks.

```ruby
# bad
puts 'Hello!'
BEGIN { puts 'Initializing...' }

# good
puts 'Initializing...'
puts 'Hello!'
```

### `END` Blocks

Do not use `END` blocks. Use `Kernel#at_exit` instead.

```ruby
# bad
END { puts 'Goodbye!' }

# good
at_exit { puts 'Goodbye!' }
```

### Nested Conditionals

Avoid use of nested conditionals for flow of control.

Prefer a guard clause when you can assert invalid data.
A guard clause is a conditional statement at the top of a function that bails out as soon as it can.

```ruby
# bad
def compute_thing(thing)
  if thing[:foo]
    update_with_bar(thing[:foo])
    if thing[:foo][:bar]
      partial_compute(thing)
    else
      re_compute(thing)
    end
  end
end

# good
def compute_thing(thing)
  return unless thing[:foo]
  update_with_bar(thing[:foo])
  return re_compute(thing) unless thing[:foo][:bar]
  partial_compute(thing)
end
```

Prefer `next` in loops instead of conditional blocks.

```ruby
# bad
[0, 1, 2, 3].each do |item|
  if item > 1
    puts item
  end
end

# good
[0, 1, 2, 3].each do |item|
  next unless item > 1
  puts item
end
```

