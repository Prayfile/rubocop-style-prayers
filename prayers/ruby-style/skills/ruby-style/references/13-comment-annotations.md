## Comment Annotations

### Annotations Placement

Annotations should usually be written on the line immediately above the relevant code.

```ruby
# bad
def bar
  baz(:quux) # FIXME: This has crashed occasionally since v3.2.1.
end

# good
def bar
  # FIXME: This has crashed occasionally since v3.2.1.
  baz(:quux)
end
```

### Annotations Keyword Format

The annotation keyword is followed by a colon and a space, then a note describing the problem.

```ruby
# bad
def bar
  # FIXME This has crashed occasionally since v3.2.1.
  baz(:quux)
end

# good
def bar
  # FIXME: This has crashed occasionally since v3.2.1.
  baz(:quux)
end
```

### Multi-line Annotations Indentation

If multiple lines are required to describe the problem, subsequent lines should be indented three spaces after the `#` (one general plus two for indentation purposes).

```ruby
def bar
  # FIXME: This has crashed occasionally since v3.2.1. It may
  #   be related to the BarBazUtil upgrade.
  baz(:quux)
end
```

### Inline Annotations

In cases where the problem is so obvious that any documentation would be redundant, annotations may be left at the end of the offending line with no note.
This usage should be the exception and not the rule.

```ruby
def bar
  sleep 100 # OPTIMIZE
end
```

### `TODO`

Use `TODO` to note missing features or functionality that should be added at a later date.

### `FIXME`

Use `FIXME` to note broken code that needs to be fixed.

### `OPTIMIZE`

Use `OPTIMIZE` to note slow or inefficient code that may cause performance problems.

### `HACK`

Use `HACK` to note code smells where questionable coding practices were used and should be refactored away.

### `REVIEW`

Use `REVIEW` to note anything that should be looked at to confirm it is working as intended.
For example: `REVIEW: Are we sure this is how the client does X currently?`

### Document Annotations

Use other custom annotation keywords if it feels appropriate, but be sure to document them in your project's `README` or similar.

