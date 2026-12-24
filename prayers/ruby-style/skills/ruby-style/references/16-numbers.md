## Numbers

### Underscores in Numerics

Add underscores to large numeric literals to improve their readability.

```ruby
# bad - how many 0s are there?
num = 1000000

# good - much easier to parse for the human brain
num = 1_000_000
```

### Numeric Literal Prefixes

Prefer lowercase letters for numeric literal prefixes.
`0o` for octal, `0x` for hexadecimal and `0b` for binary.
Do not use `0d` prefix for decimal literals.

```ruby
# bad
num = 01234
num = 0O1234
num = 0X12AB
num = 0B10101
num = 0D1234
num = 0d1234

# good - easier to separate digits from the prefix
num = 0o1234
num = 0x12AB
num = 0b10101
num = 1234
```

### Integer Type Checking

Use `Integer` to check the type of an integer number.
Since `Fixnum` is platform-dependent, checking against it will return different results on 32-bit and 64-bit machines.

```ruby
timestamp = Time.now.to_i

# bad
timestamp.is_a?(Fixnum)
timestamp.is_a?(Bignum)

# good
timestamp.is_a?(Integer)
```

### Random Numbers

Prefer to use ranges when generating random numbers instead of integers with offsets, since it clearly states your intentions.
Imagine simulating a roll of a dice:

```ruby
# bad
rand(6) + 1

# good
rand(1..6)
```

### Float Division

When performing float-division on two integers, either use `fdiv` or convert one of the integers to float.

```ruby
# bad
a.to_f / b.to_f

# good
a.to_f / b
a / b.to_f
a.fdiv(b)
```

### Float Comparison

Avoid (in)equality comparisons of floats as they are unreliable.

Floating point values are inherently inaccurate, and comparing them for exact equality is almost never the desired semantics. Comparison via the `==/!=` operators checks floating-point value representation to be exactly the same, which is very unlikely if you perform any arithmetic operations involving precision loss.

```ruby
# bad
x == 0.1
x != 0.1

# good - using BigDecimal
x.to_d == 0.1.to_d

# good - not an actual float comparison
x == Float::INFINITY

# good
(x - 0.1).abs < Float::EPSILON

# good
tolerance = 0.0001
(x - 0.1).abs < tolerance

# Or some other epsilon based type of comparison:
# https://www.embeddeduse.com/2019/08/26/qt-compare-two-floats/
```

### Exponential Notation

When using exponential notation for numbers, prefer using the normalized scientific notation, which uses a mantissa between 1 (inclusive) and 10 (exclusive). Omit the exponent altogether if it is zero.

The goal is to avoid confusion between powers of ten and exponential notation, as one quickly reading `10e7` could think it's 10 to the power of 7 (one then 7 zeroes) when it's actually 10 to the power of 8 (one then 8 zeroes). If you want 10 to the power of 7, you should do `1e7`.

|===
| power notation | exponential notation | output

| 10 ** 7        | 1e7                  | 10000000
| 10 ** 6        | 1e6                  | 1000000
| 10 ** 7        | 10e6                 | 10000000
|===

One could favor the alternative engineering notation, in which the exponent must always be a multiple of 3 for easy conversion to the thousand / million / ... system.

```ruby
# bad
10e6
0.3e4
11.7e5
3.14e0

# good
1e7
3e3
1.17e6
3.14
```

Alternative : engineering notation:

```ruby
# bad
3.2e7
0.1e5
12e4

# good
1e6
17e6
0.98e9
```

