# Ruby Code Guidelines

- Avoid `Struct` and `Data.define` for Ruby value objects because their constructors and typing surfaces are easy to misuse.
  Prefer explicit classes with typed readers with documentation (if necessary for more complex use cases) and clear constructors.

- Prefer positional arguments over keyword arguments for constructors in Ruby classes where call sites are specific and do not need flexible named options.
  Positional arguments are slightly faster than keyword arguments.
  Keyword arguments are an older style that were used when type safety was not enforced.
  With type checking enforced, calls are much safer so we don't need to use keyword arguments for safety and we can use positional arguments for clarity and speed.
  Keyword arguments are still useful for optional arguments and for cases where the call site is not specific and needs flexible named options with callers in many places.
  For example, for private methods, positional arguments are almost always preferred.

- Avoid unnecessary `to_s` conversions in Ruby.
  `to_s` hides `nil` by converting it to an empty string, which is misleading and can mask the real issue.
  Prefer passing the original value through or validating the expected type explicitly.
  `nil`s are fine to pass around.

- Never use the pattern of `Class.call(...)` just to do `new(...).execute` and pass the same arguments to the constructor because it's wasteful and creates stateful classes with complex coupling.
  Encourage callers to instantiate a class and use the method(s) they need directly.
  This matches a dependency injection pattern used in many languages where processor singleton classes are re-used.

## Memory Allocation

Beware of usage of `compact`, `merge`, `sort`, `uniq`, and similar methods that create new objects instead of modifying the original object in place.

Avoid code like
```Ruby
{
  key: "value"
}.merge(other_hash)
```

because it's wasteful. We should use `merge!` in many cases.
Add a comment on the line with a replacement suggestion to change the code.

The following is even worse:
```Ruby
hash.merge({
  key2: "value2",
  key3: "value3"
})
```
because it creates a new hash and we could just set the keys directly on the original hash like this:
```Ruby
hash[:key2] = "value2"
hash[:key3] = "value3"
```

`merge!` always returns the first hash.

The same applies for `compact`.
We should not write code like
```Ruby
tool_metric_tags = { flow: FLOW_NAME, scenario: scenario_tag }.compact
```
and we should give a suggestion to change it to:
```Ruby
tool_metric_tags = { flow: FLOW_NAME, scenario: scenario_tag }
tool_metric_tags.compact!
```

`compact!` will return `nil` when there are no changes to be made, so we need to be careful not to return the result of `compact!` directly when we would have returned `hash.compact` before.

`array.sort` creates a new array.
`array.sort!` modifies the original array and always returns the original array.

Beware of the usage of `uniq` and comment with suggestions for optimizations to use `uniq!` instead when possible, especially in cases where the array is expected to already be mostly unique or when it's being modified in place anyway.
`uniq!` will return `nil` if there are no duplicates, so we should not return the result of `uniq!` directly when we would have returned `array.uniq` before.

## Unique Identifiers

When available, prefer ULID with `ULID.generate` or `SecureRandom.base58` over `SecureRandom.uuid` for shorter strings that are also easier to copy by double clicking.

## Type Checking

Prefer `# typed: strict` at the top of files.
Using `strict` instead of `true` helps enforce full proper typing and checks in a few places such as for instance variables of classes.
See https://sorbet.org/docs/static for details.
Question changes that reduce type strictness without a clear reason because it's easy to reduce the strictness and often tempting for AI to get lazy and reduce strictness.
Then people will inevitably make changes that will make it even harder to increase strictness later.
