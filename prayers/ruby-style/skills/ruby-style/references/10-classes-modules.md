## Classes & Modules

### Consistent Classes

Use a consistent structure in your class definitions.

```ruby
class Person
  # extend/include/prepend go first
  extend SomeModule
  include AnotherModule
  prepend YetAnotherModule

  # inner classes
  class CustomError < StandardError
  end

  # constants are next
  SOME_CONSTANT = 20

  # afterwards we have attribute macros
  attr_reader :name

  # followed by other macros (if any)
  validates :name

  # public class methods are next in line
  def self.some_method
  end

  # initialization goes between class methods and other instance methods
  def initialize
  end

  # followed by other public instance methods
  def some_method
  end

  # protected and private methods are grouped near the end
  protected

  def some_protected_method
  end

  private

  def some_private_method
  end
end
```

### Mixin Grouping

Split multiple mixins into separate statements.

```ruby
# bad
class Person
  include Foo, Bar
end

# good
class Person
  # multiple mixins go in separate statements
  include Foo
  include Bar
end
```

### Single-line Classes

Prefer a two-line format for class definitions with no body. It is easiest to read, understand, and modify.

```ruby
# bad
FooError = Class.new(StandardError)

# okish
class FooError < StandardError; end

# ok
class FooError < StandardError
end
```

NOTE: Many editors/tools will fail to understand properly the usage of `Class.new`.
Someone trying to locate the class definition might try a grep "class FooError".
A final difference is that the name of your class is not available to the `inherited`
callback of the base class with the `Class.new` form.
In general it's better to stick to the basic two-line style.

### File Classes

Don't nest multi-line classes within classes.
Try to have such nested classes each in their own file in a folder named like the containing class.

```ruby
# bad

# foo.rb
class Foo
  class Bar
    # 30 methods inside
  end

  class Car
    # 20 methods inside
  end

  # 30 methods inside
end

# good

# foo.rb
class Foo
  # 30 methods inside
end

# foo/bar.rb
class Foo
  class Bar
    # 30 methods inside
  end
end

# foo/car.rb
class Foo
  class Car
    # 20 methods inside
  end
end
```

### Namespace Definition

Define (and reopen) namespaced classes and modules using explicit nesting.
Using the scope resolution operator can lead to surprising constant lookups due to Ruby's lexical scoping, which depends on the module nesting at the point of definition.

```ruby
module Utilities
  class Queue
  end
end

# bad
class Utilities::Store
  Module.nesting # => [Utilities::Store]

  def initialize
    # Refers to the top level ::Queue class because Utilities isn't in the
    # current nesting chain.
    @queue = Queue.new
  end
end

# good
module Utilities
  class WaitingList
    Module.nesting # => [Utilities::WaitingList, Utilities]

    def initialize
      @queue = Queue.new # Refers to Utilities::Queue
    end
  end
end
```

### Modules vs Classes

Prefer modules to classes with only class methods.
Classes should be used only when it makes sense to create instances out of them.

```ruby
# bad
class SomeClass
  def self.some_method
    # body omitted
  end

  def self.some_other_method
    # body omitted
  end
end

# good
module SomeModule
  module_function

  def some_method
    # body omitted
  end

  def some_other_method
    # body omitted
  end
end
```

### `module_function`

Prefer the use of `module_function` over `extend self` when you want to turn a module's instance methods into class methods.

```ruby
# bad
module Utilities
  extend self

  def parse_something(string)
    # do stuff here
  end

  def other_utility_method(number, string)
    # do some more stuff
  end
end

# good
module Utilities
  module_function

  def parse_something(string)
    # do stuff here
  end

  def other_utility_method(number, string)
    # do some more stuff
  end
end
```

### Liskov

When designing class hierarchies make sure that they conform to the Liskov Substitution Principle.

### SOLID design

Try to make your classes as SOLID as possible.

### Define `to_s`

Always supply a proper `to_s` method for classes that represent domain objects.

```ruby
class Person
  attr_reader :first_name, :last_name

  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end

  def to_s
    "#{first_name} #{last_name}"
  end
end
```

### `attr` Family

Use the `attr` family of functions to define trivial accessors or mutators.

```ruby
# bad
class Person
  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end

  def first_name
    @first_name
  end

  def last_name
    @last_name
  end
end

# good
class Person
  attr_reader :first_name, :last_name

  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end
end
```

### Accessor/Mutator Method Names

For accessors and mutators, avoid prefixing method names with `get_` and `set_`.
It is a Ruby convention to use attribute names for accessors (readers) and `attr_name=` for mutators (writers).

```ruby
# bad
class Person
  def get_name
    "#{@first_name} #{@last_name}"
  end

  def set_name(name)
    @first_name, @last_name = name.split(' ')
  end
end

# good
class Person
  def name
    "#{@first_name} #{@last_name}"
  end

  def name=(name)
    @first_name, @last_name = name.split(' ')
  end
end
```

### `attr`

Avoid the use of `attr`.
Use `attr_reader` and `attr_accessor` instead.

```ruby
# bad - creates a single attribute accessor (deprecated in Ruby 1.9)
attr :something, true
attr :one, :two, :three # behaves as attr_reader

# good
attr_accessor :something
attr_reader :one, :two, :three
```

### `Struct.new`

Consider using `Struct.new`, which defines the trivial accessors, constructor and comparison operators for you.

```ruby
# good
class Person
  attr_accessor :first_name, :last_name

  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end
end

# better
Person = Struct.new(:first_name, :last_name) do
end
```

### Don't Extend `Struct.new`

Don't extend an instance initialized by `Struct.new`.
Extending it introduces a superfluous class level and may also introduce weird errors if the file is required multiple times.

```ruby
# bad
class Person < Struct.new(:first_name, :last_name)
end

# good
Person = Struct.new(:first_name, :last_name)
```

### Don't Extend `Data.define`

Don't extend an instance initialized by `Data.define`.
Extending it introduces a superfluous class level.

```ruby
# bad
class Person < Data.define(:first_name, :last_name)
end

Person.ancestors
# => [Person, #<Class:0x0000000105abed88>, Data, Object, (...)]

# good
Person = Data.define(:first_name, :last_name)

Person.ancestors
# => [Person, Data, Object, (...)]
```

### Duck Typing

Prefer duck-typing over inheritance.

```ruby
# bad
class Animal
  # abstract method
  def speak
  end
end

# extend superclass
class Duck < Animal
  def speak
    puts 'Quack! Quack'
  end
end

# extend superclass
class Dog < Animal
  def speak
    puts 'Bau! Bau!'
  end
end

# good
class Duck
  def speak
    puts 'Quack! Quack'
  end
end

class Dog
  def speak
    puts 'Bau! Bau!'
  end
end
```

### No Class Vars

Avoid the usage of class (`@@`) variables due to their "nasty" behavior in inheritance.

```ruby
class Parent
  @@class_var = 'parent'

  def self.print_class_var
    puts @@class_var
  end
end

class Child < Parent
  @@class_var = 'child'
end

Parent.print_class_var # => will print 'child'
```

As you can see all the classes in a class hierarchy actually share one class variable.
Class instance variables should usually be preferred over class variables.

### Leverage Access Modifiers (e.g. `private` and `protected`)

Assign proper visibility levels to methods (`private`, `protected`) in accordance with their intended usage.
Don't go off leaving everything `public` (which is the default).

### Access Modifiers Indentation

Indent the `public`, `protected`, and `private` methods as much as the method definitions they apply to.
Leave one blank line above the visibility modifier and one blank line below in order to emphasize that it applies to all methods below it.

```ruby
# good
class SomeClass
  def public_method
    # some code
  end

  private

  def private_method
    # some code
  end

  def another_private_method
    # some code
  end
end
```

### Defining Class Methods

Use `def self.method` to define class methods.
This makes the code easier to refactor since the class name is not repeated.

```ruby
class TestClass
  # bad
  def TestClass.some_method
    # body omitted
  end

  # good
  def self.some_other_method
    # body omitted
  end

  # Also possible and convenient when you
  # have to define many class methods.
  class << self
    def first_method
      # body omitted
    end

    def second_method_etc
      # body omitted
    end
  end
end
```

### Alias Method Lexically

Prefer `alias` when aliasing methods in lexical class scope as the resolution of `self` in this context is also lexical, and it communicates clearly to the user that the indirection of your alias will not be altered at runtime or by any subclass unless made explicit.

```ruby
class Westerner
  def first_name
    @names.first
  end

  alias given_name first_name
end
```

Since `alias`, like `def`, is a keyword, prefer bareword arguments over symbols or strings.
In other words, do `alias foo bar`, not `alias :foo :bar`.

Also be aware of how Ruby handles aliases and inheritance: an alias references the method that was resolved at the time the alias was defined; it is not dispatched dynamically.

```ruby
class Fugitive < Westerner
  def first_name
    'Nobody'
  end
end
```

In this example, `Fugitive#given_name` would still call the original `Westerner#first_name` method, not `Fugitive#first_name`.
To override the behavior of `Fugitive#given_name` as well, you'd have to redefine it in the derived class.

```ruby
class Fugitive < Westerner
  def first_name
    'Nobody'
  end

  alias given_name first_name
end
```

### `alias_method`

Always use `alias_method` when aliasing methods of modules, classes, or singleton classes at runtime, as the lexical scope of `alias` leads to unpredictability in these cases.

```ruby
module Mononymous
  def self.included(other)
    other.class_eval { alias_method :full_name, :given_name }
  end
end

class Sting < Westerner
  include Mononymous
end
```

### Class and `self`

When class (or module) methods call other such methods, omit the use of a leading `self` or own name followed by a `.` when calling other such methods.
This is often seen in "service classes" or other similar concepts where a class is treated as though it were a function.
This convention tends to reduce repetitive boilerplate in such classes.

```ruby
class TestClass
  # bad - more work when class renamed/method moved
  def self.call(param1, param2)
    TestClass.new(param1).call(param2)
  end

  # bad - more verbose than necessary
  def self.call(param1, param2)
    self.new(param1).call(param2)
  end

  # good
  def self.call(param1, param2)
    new(param1).call(param2)
  end

  # ...other methods...
end
```

### Defining Constants within a Block

Do not define constants within a block, since the block's scope does not isolate or namespace the constant in any way.

Define the constant outside of the block instead, or use a variable or method if defining the constant in the outer scope would be problematic.

```ruby
# bad - FILES_TO_LINT is now defined globally
task :lint do
  FILES_TO_LINT = Dir['lib/*.rb']
  # ...
end

# good - files_to_lint is only defined inside the block
task :lint do
  files_to_lint = Dir['lib/*.rb']
  # ...
end
```

