## Percent Literals

### `%q` shorthand

Use `%()` (it's a shorthand for `%Q`) for single-line strings which require both interpolation and embedded double-quotes.
For multi-line strings, prefer heredocs.

```ruby
# bad (no interpolation needed)
%(<div class="text">Some text</div>)
# should be '<div class="text">Some text</div>'

# bad (no double-quotes)
%(This is #{quality} style)
# should be "This is #{quality} style"

# bad (multiple lines)
%(<div>\n<span class="big">#{exclamation}</span>\n</div>)
# should be a heredoc.

# good (requires interpolation, has quotes, single line)
%(<tr><td class="name">#{name}</td>)
```

### `%q`

Avoid `%()` or the equivalent `%q()` unless you have a string with both `'` and `"` in it.
Regular string literals are more readable and should be preferred unless a lot of characters would have to be escaped in them.

```ruby
# bad
name = %q(Bruce Wayne)
time = %q(8 o'clock)
question = %q("What did you say?")

# good
name = 'Bruce Wayne'
time = "8 o'clock"
question = '"What did you say?"'
quote = %q(<p class='quote'>"What did you say?"</p>)
```

### `%r`

Use `%r` only for regular expressions matching _at least_ one `/` character.

```ruby
# bad
%r{\s+}

# good
%r{^/(.*)$}
%r{^/blog/2011/(.*)$}
```

### `%x`

Avoid the use of `%x` unless you're going to execute a command with backquotes in it (which is rather unlikely).

```ruby
# bad
date = %x(date)

# good
date = `date`
echo = %x(echo `date`)
```

### `%s`

Avoid the use of `%s`.
It seems that the community has decided `:"some string"` is the preferred way to create a symbol with spaces in it.

```ruby
# bad
%s(some symbol)

# good
:"some symbol"
```

### Percent Literal Braces

Use the braces that are the most appropriate for the various kinds of percent literals.

 * `()` for string literals (`%q`, `%Q`).
 * `[]` for array literals (`%w`, `%i`, `%W`, `%I`) as it is aligned with the standard array literals.
 * `{}` for regexp literals (`%r`) since parentheses often appear inside regular expressions. That's why a less common character with `{` is usually the best delimiter for `%r` literals.
 * `()` for all other literals (e.g. `%s`, `%x`)

```ruby
# bad
%q{"Test's king!", John said.}

# good
%q("Test's king!", John said.)

# bad
%w(one two three)
%i(one two three)

# good
%w[one two three]
%i[one two three]

# bad
%r((\w+)-(\d+))
%r{\w{1,2}\d{2,5}}

# good
%r{(\w+)-(\d+)}
%r|\w{1,2}\d{2,5}|
```

