## Source Code Layout

Nearly everybody is convinced that every style but their own is
ugly and unreadable. Leave out the "but their own" and they're
probably right...

### Source Encoding

Use `UTF-8` as the source file encoding.

UTF-8 has been the default source file encoding since Ruby 2.0.

### Tabs or Spaces?

Use only spaces for indentation. No hard tabs.

### Indentation

Use two spaces per indentation level (aka soft tabs).

```ruby
# bad - four spaces
def some_method
    do_something
end

# good
def some_method
  do_something
end
```

### Maximum Line Length

Limit lines to 80 characters.

Most editors and IDEs have configuration options to help you with that.
They would typically highlight lines that exceed the length limit.

Why Bother with 80 characters in a World of Modern Widescreen Displays?

A lot of people these days feel that a maximum line length of 80 characters is
just a remnant of the past and makes little sense today. After all - modern
displays can easily fit 200+ characters on a single line.  Still, there are some
important benefits to be gained from sticking to shorter lines of code.

First, and foremost - numerous studies have shown that humans read much faster
vertically and very long lines of text impede the reading process. As noted
earlier, one of the guiding principles of this style guide is to optimize the
code we write for human consumption.

Additionally, limiting the required editor window width makes it possible to
have several files open side-by-side, and works well when using code review
tools that present the two versions in adjacent columns.

The default wrapping in most tools disrupts the visual structure of the code,
making it more difficult to understand. The limits are chosen to avoid wrapping
in editors with the window width set to 80, even if the tool places a marker
glyph in the final column when wrapping lines. Some web based tools may not
offer dynamic line wrapping at all.

Some teams strongly prefer a longer line length. For code maintained exclusively
or primarily by a team that can reach agreement on this issue, it is okay to
increase the line length limit up to 100 characters, or all the way up
to 120 characters. Please, restrain the urge to go beyond 120 characters.

### No Trailing Whitespace

Avoid trailing whitespace.

Most editors and IDEs have configuration options to visualize trailing whitespace and
to remove it automatically on save.

### Line Endings

Use Unix-style line endings.

[TIP]
If you're using Git you might want to add the following configuration setting to protect your project from Windows line endings creeping in:

```console
$ git config --global core.autocrlf true
```

### Should I Terminate Files with a Newline?

End each file with a newline.

This should be done via editor configuration, not manually.

### Should I Terminate Expressions with `;`?

Don't use `;` to terminate statements and expressions.

```ruby
# bad
puts 'foobar'; # superfluous semicolon

# good
puts 'foobar'
```

### One Expression Per Line

Use one expression per line.

```ruby
# bad
puts 'foo'; puts 'bar' # two expressions on the same line

# good
puts 'foo'
puts 'bar'

puts 'foo', 'bar' # this applies to puts in particular
```

### Operator Method Call

Avoid dot where not required for operator method calls.

```ruby
# bad
num.+ 42

# good
num + 42
```

### Spaces and Operators

Use spaces around operators, after commas, colons and semicolons.
Whitespace might be (mostly) irrelevant to the Ruby interpreter, but its proper use is the key to writing easily readable code.

```ruby
# bad
sum=1+2
a,b=1,2
class FooError<StandardError;end

# good
sum = 1 + 2
a, b = 1, 2
class FooError < StandardError; end
```

There are a few exceptions:

- Exponent operator:

```ruby
# bad
e = M * c ** 2

# good
e = M * c**2
```

- Slash in rational literals:

```ruby
# bad
o_scale = 1 / 48r

# good
o_scale = 1/48r
```

- Safe navigation operator:

```ruby
# bad
foo &. bar
foo &.bar
foo&. bar

# good
foo&.bar
```

### Safe navigation

Avoid long chains of `&.`. The longer the chain is, the harder it becomes to track what
on it could be returning a `nil`. Replace with `.` and an explicit check.
E.g. if users are guaranteed to have an address and addresses are guaranteed to have a zip code:

```ruby
# bad
user&.address&.zip&.upcase

# good
user && user.address.zip.upcase
```

If such a change introduces excessive conditional logic, consider other approaches, such as delegation:
```ruby
# bad
user && user.address && user.address.zip && user.address.zip.upcase

# good
class User
  def zip
    address&.zip
  end
end
user&.zip&.upcase
```

### Spaces and Braces

No spaces after `(`, `[` or before `]`, `)`.
Use spaces around `{` and before `}`.

```ruby
# bad
some( arg ).other
[ 1, 2, 3 ].each{|e| puts e}

# good
some(arg).other
[1, 2, 3].each { |e| puts e }
```

`{` and `}` deserve a bit of clarification, since they are used for block and hash literals, as well as string interpolation.

For hash literals two styles are considered acceptable.
The first variant is slightly more readable (and arguably more popular in the Ruby community in general).
The second variant has the advantage of adding visual difference between block and hash literals.
Whichever one you pick - apply it consistently.

```ruby
# good - space after { and before }
{ one: 1, two: 2 }

# good - no space after { and before }
{one: 1, two: 2}
```

With interpolated expressions, there should be no padded-spacing inside the braces.

```ruby
# bad
"From: #{ user.first_name }, #{ user.last_name }"

# good
"From: #{user.first_name}, #{user.last_name}"
```

### No Space after Bang

No space after `!`.

```ruby
# bad
! something

# good
!something
```

### No Space inside Range Literals

No space inside range literals.

```ruby
# bad
1 .. 3
'a' ... 'z'

# good
1..3
'a'...'z'
```

### Indent `when` to `case`

Indent `when` as deep as `case`.

```ruby
# bad
case
  when song.name == 'Misty'
    puts 'Not again!'
  when song.duration > 120
    puts 'Too long!'
  when Time.now.hour > 21
    puts "It's too late"
  else
    song.play
end

# good
case
when song.name == 'Misty'
  puts 'Not again!'
when song.duration > 120
  puts 'Too long!'
when Time.now.hour > 21
  puts "It's too late"
else
  song.play
end
```

A Bit of History
This is the style established in both "The Ruby Programming Language" and "Programming Ruby".
Historically it is derived from the fact that `case` and `switch` statements are not blocks, hence should not be indented, and the `when` and `else` keywords are labels (compiled in the C language, they are literally labels for `JMP` calls).

### Indent Conditional Assignment

When assigning the result of a conditional expression to a variable, preserve the usual alignment of its branches.

```ruby
# bad - pretty convoluted
kind = case year
when 1850..1889 then 'Blues'
when 1890..1909 then 'Ragtime'
when 1910..1929 then 'New Orleans Jazz'
when 1930..1939 then 'Swing'
when 1940..1950 then 'Bebop'
else 'Jazz'
end

result = if some_cond
  calc_something
else
  calc_something_else
end

# good - it's apparent what's going on
kind = case year
       when 1850..1889 then 'Blues'
       when 1890..1909 then 'Ragtime'
       when 1910..1929 then 'New Orleans Jazz'
       when 1930..1939 then 'Swing'
       when 1940..1950 then 'Bebop'
       else 'Jazz'
       end

result = if some_cond
           calc_something
         else
           calc_something_else
         end

# good (and a bit more width efficient)
kind =
  case year
  when 1850..1889 then 'Blues'
  when 1890..1909 then 'Ragtime'
  when 1910..1929 then 'New Orleans Jazz'
  when 1930..1939 then 'Swing'
  when 1940..1950 then 'Bebop'
  else 'Jazz'
  end

result =
  if some_cond
    calc_something
  else
    calc_something_else
  end
```

### Empty Lines between Methods

Use empty lines between method definitions and also to break up methods into logical paragraphs internally.

```ruby
# bad
def some_method
  data = initialize(options)
  data.manipulate!
  data.result
end
def some_other_method
  result
end

# good
def some_method
  data = initialize(options)

  data.manipulate!

  data.result
end

def some_other_method
  result
end
```

### Two or More Empty Lines

Don't use several empty lines in a row.

```ruby
# bad - It has two empty lines.
some_method

some_method

# good
some_method

some_method
```

### Empty Lines after Module Inclusion

Use empty lines after module inclusion methods (`extend`, `include` and `prepend`).

```ruby
# bad
class Foo
  extend SomeModule
  include AnotherModule
  prepend YetAnotherModule
  def foo; end
end

# good
class Foo
  extend SomeModule
  include AnotherModule
  prepend YetAnotherModule

  def foo; end
end
```

### Empty Lines around Attribute Accessor

Use empty lines around attribute accessor.

```ruby
# bad
class Foo
  attr_reader :foo
  def foo
    # do something...
  end
end

# good
class Foo
  attr_reader :foo

  def foo
    # do something...
  end
end
```

### Empty Lines around Access Modifier

Use empty lines around access modifier.

```ruby
# bad
class Foo
  def bar; end
  private
  def baz; end
end

# good
class Foo
  def bar; end

  private

  def baz; end
end
```

### Empty Lines around Bodies

Don't use empty lines around method, class, module, block bodies.

```ruby
# bad
class Foo

  def foo

    begin

      do_something do

        something

      end

    rescue

      something

    end

    true

  end

end

# good
class Foo
  def foo
    begin
      do_something do
        something
      end
    rescue
      something
    end
  end
end
```

### Trailing Comma in Method Arguments

Avoid comma after the last parameter in a method call, especially when the parameters are not on separate lines.

```ruby
# bad - easier to move/add/remove parameters, but still not preferred
some_method(
  size,
  count,
  color,
)

# bad
some_method(size, count, color, )

# good
some_method(size, count, color)
```

### Spaces around Equals

Use spaces around the `=` operator when assigning default values to method parameters:

```ruby
# bad
def some_method(arg1=:default, arg2=nil, arg3=[])
  # do something...
end

# good
def some_method(arg1 = :default, arg2 = nil, arg3 = [])
  # do something...
end
```

While several Ruby books suggest the first style, the second is much more
prominent in practice (and arguably a bit more readable).

### Line Continuation in Expressions

Avoid line continuation with `\` where not required.
In practice, avoid using line continuations for anything but string concatenation.

```ruby
# bad (\ is not needed here)
result = 1 - \
         2

# bad (\ is required, but still ugly as hell)
result = 1 \
         - 2

# good
result = 1 -
         2

long_string = 'First part of the long string' \
              ' and second part of the long string'
```

### Multi-line Method Chains

Adopt a consistent multi-line method chaining style.
There are two popular styles in the Ruby community, both of which are considered good - leading `.`  and trailing `.`.

#### Leading `.`

When continuing a chained method call on another line, keep the `.` on the second line.

```ruby
# bad - need to consult first line to understand second line
one.two.three.
  four

# good - it's immediately clear what's going on the second line
one.two.three
  .four
```

#### Trailing `.`

When continuing a chained method call on another line, include the `.` on the first line to indicate that the expression continues.

```ruby
# bad - need to read ahead to the second line to know that the chain continues
one.two.three
  .four

# good - it's immediately clear that the expression continues beyond the first line
one.two.three.
  four
```

A discussion on the merits of both alternative styles can be found here.

### Method Arguments Alignment

Align the arguments of a method call if they span more than one line.
When aligning arguments is not appropriate due to line-length constraints, single indent for the lines after the first is also acceptable.

```ruby
# starting point (line is too long)
def send_mail(source)
  Mailer.deliver(to: 'bob@example.com', from: 'us@example.com', subject: 'Important message', body: source.text)
end

# bad (double indent)
def send_mail(source)
  Mailer.deliver(
      to: 'bob@example.com',
      from: 'us@example.com',
      subject: 'Important message',
      body: source.text)
end

# good
def send_mail(source)
  Mailer.deliver(to: 'bob@example.com',
                 from: 'us@example.com',
                 subject: 'Important message',
                 body: source.text)
end

# good (normal indent)
def send_mail(source)
  Mailer.deliver(
    to: 'bob@example.com',
    from: 'us@example.com',
    subject: 'Important message',
    body: source.text
  )
end
```

### Implicit Options Hash

IMPORTANT: As of Ruby 2.7 braces around an options hash are no longer
optional.

Omit the outer braces around an implicit options hash.

```ruby
# bad
user.set({ name: 'John', age: 45, permissions: { read: true } })

# good
user.set(name: 'John', age: 45, permissions: { read: true })
```

### DSL Method Calls

Omit both the outer braces and parentheses for methods that are part of an internal DSL (e.g., Rake, Rails, RSpec).

```ruby
class Person < ActiveRecord::Base
  # bad
  attr_reader(:name, :age)
  # good
  attr_reader :name, :age

  # bad
  validates(:name, { presence: true, length: { within: 1..10 } })
  # good
  validates :name, presence: true, length: { within: 1..10 }
end
```

### Space in Method Calls

Do not put a space between a method name and the opening parenthesis.

```ruby
# bad
puts (x + y)

# good
puts(x + y)
```

### Space in Brackets Access

Do not put a space between a receiver name and the opening brackets.

```ruby
# bad
collection [index_or_key]

# good
collection[index_or_key]
```

### Multi-line Arrays Alignment

Align the elements of array literals spanning multiple lines.

```ruby
# bad - single indent
menu_item = %w[Spam Spam Spam Spam Spam Spam Spam Spam
  Baked beans Spam Spam Spam Spam Spam]

# good
menu_item = %w[
  Spam Spam Spam Spam Spam Spam Spam Spam
  Baked beans Spam Spam Spam Spam Spam
]

# good
menu_item =
  %w[Spam Spam Spam Spam Spam Spam Spam Spam
     Baked beans Spam Spam Spam Spam Spam]
```

