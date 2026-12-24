## Gemfile and Gemspec

### No `RUBY_VERSION` in the gemspec

The gemspec should not contain `RUBY_VERSION` as a condition to switch dependencies.
`RUBY_VERSION` is determined by `rake release`, so users may end up with wrong dependency.

```ruby
# bad
Gem::Specification.new do |s|
  if RUBY_VERSION >= '2.5'
    s.add_dependency 'gem_a'
  else
    s.add_dependency 'gem_b'
  end
end
```

Fix by either:

- Post-install messages.
- Add both gems as dependency (if permissible).
- If development dependencies, move to Gemfile.

### `add_dependency` vs `add_runtime_dependency`

Prefer `add_dependency` over `add_runtime_dependency` because `add_runtime_dependency` is considered soft-deprecated
and the Bundler team recommends `add_dependency`.

```ruby
# bad
Gem::Specification.new do |s|
  s.add_runtime_dependency 'gem_a'
end

# good
Gem::Specification.new do |s|
  s.add_dependency 'gem_a'
end
```

See https://github.com/rubygems/rubygems/issues/7799#issuecomment-2192720316 for details.

