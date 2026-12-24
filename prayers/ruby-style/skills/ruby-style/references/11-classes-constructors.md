## Classes: Constructors

### Factory Methods

Consider adding factory methods to provide additional sensible ways to create instances of a particular class.

```ruby
class Person
  def self.create(options_hash)
    # body omitted
  end
end
```

### Disjunctive Assignment in Constructor

In constructors, avoid unnecessary disjunctive assignment (`||=`) of instance variables.
Prefer plain assignment.
In ruby, instance variables (beginning with an `@`) are nil until assigned a value, so in most cases the disjunction is unnecessary.

```ruby
# bad
def initialize
  @x ||= 1
end

# good
def initialize
  @x = 1
end
```

