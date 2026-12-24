## Exceptions

### `raise` vs `fail`

Prefer `raise` over `fail` for exceptions.

```ruby
# bad
fail SomeException, 'message'

# good
raise SomeException, 'message'
```

### Raising Explicit `RuntimeError`

Don't specify `RuntimeError` explicitly in the two argument version of `raise`.

```ruby
# bad
raise RuntimeError, 'message'

# good - signals a RuntimeError by default
raise 'message'
```

### Raising `Exception`

Don't raise `Exception`.
A plain `rescue` only rescues `StandardError`, so catching it takes a <<no-blind-rescues,blind rescue>> of `Exception`, which traps signals and calls to `exit` as well.
Raise a more specific exception class instead, or just pass a message to get a `RuntimeError`.

```ruby
# bad
raise Exception, 'message'

# good
raise ArgumentError, 'message'

# good - signals a RuntimeError by default
raise 'message'
```

### Exception Class Messages

Prefer supplying an exception class and a message as two separate arguments to `raise`, instead of an exception instance.

```ruby
# bad
raise SomeException.new('message')
# Note that there is no way to do `raise SomeException.new('message'), backtrace`.

# good
raise SomeException, 'message'
# Consistent with `raise SomeException, 'message', backtrace`.
```

### `return` from `ensure`

Do not return from an `ensure` block.
If you explicitly return from a method inside an `ensure` block, the return will take precedence over any exception being raised, and the method will return as if no exception had been raised at all.
In effect, the exception will be silently thrown away.

```ruby
# bad
def foo
  raise
ensure
  return 'very bad idea'
end
```

### Implicit `begin`

Use _implicit begin blocks_ where possible.

```ruby
# bad
def foo
  begin
    # main logic goes here
  rescue
    # failure handling goes here
  end
end

# good
def foo
  # main logic goes here
rescue
  # failure handling goes here
end
```

### Contingency Methods

Mitigate the proliferation of `begin` blocks by using _contingency methods_ (a term coined by Avdi Grimm).

```ruby
# bad
begin
  something_that_might_fail
rescue IOError
  # handle IOError
end

begin
  something_else_that_might_fail
rescue IOError
  # handle IOError
end

# good
def with_io_error_handling
  yield
rescue IOError
  # handle IOError
end

with_io_error_handling { something_that_might_fail }

with_io_error_handling { something_else_that_might_fail }
```

### Suppressing Exceptions

Don't suppress exceptions.

```ruby
# bad
begin
  do_something # an exception occurs here
rescue SomeError
end

# good
begin
  do_something # an exception occurs here
rescue SomeError
  handle_exception
end

# good
begin
  do_something # an exception occurs here
rescue SomeError
  # Notes on why exception handling is not performed
end

# good
do_something rescue nil
```

### Using `rescue` as a Modifier

Avoid using `rescue` in its modifier form.

```ruby
# bad - this catches exceptions of StandardError class and its descendant classes
read_file rescue handle_error($!)

# good - this catches only the exceptions of Errno::ENOENT class and its descendant classes
def foo
  read_file
rescue Errno::ENOENT => e
  handle_error(e)
end
```

### Using Exceptions for Flow of Control

Don't use exceptions for flow of control.

```ruby
# bad
begin
  n / d
rescue ZeroDivisionError
  puts 'Cannot divide by 0!'
end

# good
if d.zero?
  puts 'Cannot divide by 0!'
else
  n / d
end
```

### Blind Rescues

Avoid rescuing the `Exception` class.
This will trap signals and calls to `exit`, requiring you to `kill -9` the process.

```ruby
# bad
begin
  # calls to exit and kill signals will be caught (except kill -9)
  exit
rescue Exception
  puts "you didn't really want to exit, right?"
  # exception handling
end

# good
begin
  # a blind rescue rescues from StandardError, not Exception as many
  # programmers assume.
rescue => e
  # exception handling
end

# also good
begin
  # an exception occurs here
rescue StandardError => e
  # exception handling
end
```

### Exception Rescuing Ordering

Put more specific exceptions higher up the rescue chain, otherwise they'll never be rescued from.

```ruby
# bad
begin
  # some code
rescue StandardError => e
  # some handling
rescue IOError => e
  # some handling that will never be executed
end

# good
begin
  # some code
rescue IOError => e
  # some handling
rescue StandardError => e
  # some handling
end
```

### Standard Exceptions

Prefer the use of exceptions from the standard library over introducing new exception classes.

