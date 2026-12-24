## Regular Expressions

Some people, when confronted with a problem, think
"I know, I'll use regular expressions." Now they have two problems.

### Plain Text Search

Don't use regular expressions if you just need plain text search in string.

```ruby
foo = 'I am an example string'

# bad - using a regular expression is an overkill here
foo =~ /example/

# good
foo['example']
```

### Using Regular Expressions as String Indexes

For simple constructions you can use regexp directly through string index.

```ruby
match = string[/regexp/]             # get content of matched regexp
first_group = string[/text(grp)/, 1] # get content of captured group
string[/text (grp)/, 1] = 'replace'  # string => 'text replace'
```

### Prefer Non-capturing Groups

Use non-capturing groups when you don't use the captured result.

```ruby
# bad
/(first|second)/

# good
/(?:first|second)/
```

### Do not mix named and numbered captures

Do not mix named captures and numbered captures in a Regexp literal.
Because numbered capture is ignored if they're mixed.

```ruby
# bad - There is no way to access `(BAR)` capturing.
m = /(?<foo>FOO)(BAR)/.match('FOOBAR')
p m[:foo] # => "FOO"
p m[1]    # => "FOO"
p m[2]    # => nil   - not "BAR"

# good - Both captures are accessible with names.
m = /(?<foo>FOO)(?<bar>BAR)/.match('FOOBAR')
p m[:foo] # => "FOO"
p m[:bar] # => "BAR"

# good - `(?:BAR)` is non-capturing grouping.
m = /(?<foo>FOO)(?:BAR)/.match('FOOBAR')
p m[:foo] # => "FOO"

# good - Both captures are accessible with numbers.
m = /(FOO)(BAR)/.match('FOOBAR')
p m[1] # => "FOO"
p m[2] # => "BAR"
```

### Refer named regexp captures by name

Prefer using names to refer named regexp captures instead of numbers.

```ruby
# bad
m = /(?<foo>FOO)(?<bar>BAR)/.match('FOOBAR')
p m[1] # => "FOO"
p m[2] # => "BAR"

# good
m = /(?<foo>FOO)(?<bar>BAR)/.match('FOOBAR')
p m[:foo] # => "FOO"
p m[:bar] # => "BAR"
```

### Avoid Perl-style Last Regular Expression Group Matchers

Don't use the cryptic Perl-legacy variables denoting last regexp group matches (`$1`, `$2`, etc).
Use `Regexp.last_match(n)` instead.

```ruby
/(regexp)/ =~ string
...

# bad
process $1

# good
process Regexp.last_match(1)
```

### Avoid Numbered Groups

Avoid using numbered groups as it can be hard to track what they contain.
Named groups can be used instead.

```ruby
# bad
/(regexp)/ =~ string
# some code
process Regexp.last_match(1)

# good
/(?<meaningful_var>regexp)/ =~ string
# some code
process meaningful_var
```

### Limit Escapes

Character classes have only a few special characters you should care about: `^`, `-`, `\`, `]`, so don't escape `.` or brackets in `[]`.

### Caret and Dollar Regexp

Be careful with `^` and `$` as they match start/end of line, not string endings.
If you want to match the whole string use: `\A` and `\z` (not to be confused with `\Z` which is the equivalent of `/\n?\z/`).

```ruby
string = "some injection\nusername"
string[/^username$/]   # matches
string[/\Ausername\z/] # doesn't match
```

### Multi-line Regular Expressions

Use `x` (free-spacing) modifier for multi-line regexps.

NOTE: That's known as free-spacing mode. In this mode leading and trailing whitespace is ignored.

```ruby
# bad
regex = /start\
\s\
(group)\
(?:alt1|alt2)\
end/

# good
regexp = /
  start
  \s
  (group)
  (?:alt1|alt2)
  end
/x
```

### Comment Complex Regular Expressions

Use `x` modifier for complex regexps.
This makes them more readable and you can add some useful comments.

```ruby
regexp = /
  start         # some text
  \s            # white space char
  (group)       # first group
  (?:alt1|alt2) # some alternation
  end
/x
```

### Use `gsub` with a Block or a Hash for Complex Replacements

For complex replacements `sub`/`gsub` can be used with a block or a hash.

```ruby
words = 'foo bar'
words.sub(/f/, 'f' => 'F') # => 'Foo bar'
words.gsub(/\w+/) { |word| word.capitalize } # => 'Foo Bar'
```

