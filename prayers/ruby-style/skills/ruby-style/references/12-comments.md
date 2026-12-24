## Comments

Good code is its own best documentation.
As you're about to add a comment, ask yourself, "How can I improve the code so that this comment isn't needed?".
Improve the code and then document it to make it even clearer.

### No Comments

Write self-documenting code and ignore the rest of this section. Seriously!

### Rationale Comments

If the _how_ can be made self-documenting, but not the _why_ (e.g. the code works around non-obvious library behavior, or implements an algorithm from an academic paper), add a comment explaining the rationale behind the code.

```ruby
# bad

x = BuggyClass.something.dup

def compute_dependency_graph
  ...30 lines of recursive graph merging...
end

# good

# BuggyClass returns an internal object, so we have to dup it to modify it.
x = BuggyClass.something.dup

# This is algorithm 6.4(a) from Worf & Yar's _Amazing Graph Algorithms_ (2243).
def compute_dependency_graph
  ...30 lines of recursive graph merging...
end
```

### English Comments

Write comments in English.

### Hash Space

Use one space between the leading `#` character of the comment and the text of the comment.

```ruby
# bad
#some comment

# good
# some comment
```

### English Syntax

Comments longer than a word are capitalized and use punctuation.
Use one space after periods.

### No Superfluous Comments

Avoid superfluous comments.

```ruby
# bad
counter += 1 # Increments counter by one.
```

### Comment Upkeep

Keep existing comments up-to-date.
An outdated comment is worse than no comment at all.

### Refactor, Don't Comment

Good code is like a good joke: it needs no explanation.

Avoid writing comments to explain bad code.
Refactor the code to make it self-explanatory.
("Do or do not - there is no try." Yoda)

