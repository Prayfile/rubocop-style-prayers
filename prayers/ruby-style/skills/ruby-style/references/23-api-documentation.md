## API Documentation

### YARD

Use YARD and its conventions for API documentation.

### RD (Block) Comments

Don't use block comments.
They cannot be preceded by whitespace and are not as easy to spot as regular comments.

```ruby
# bad
=begin
comment line
another comment line
=end

# good
# comment line
# another comment line
```

From Perl's POD to RD
This is not really a block comment syntax, but more of
an attempt to emulate Perl's POD documentation system.

There's an rdtool for Ruby that's pretty similar to POD.
Basically `rdtool` scans a file for `=begin` and `=end` pairs, and extracts
the text between them all. This text is assumed to be documentation in
RD format.
You can read more about it
here.

RD predated the rise of RDoc and YARD and was effectively obsoleted by them.

