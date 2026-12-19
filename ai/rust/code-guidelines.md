# Rust Code Guidelines

## Tests

- Put tests in their own files under the crate's `tests/` folder, with one file for each module, such as `tests/results.rs` for `src/results.rs`.
  A change to a test then stays out of the source file's diff, and a change to the source leaves the test files alone.
- Keep a `#[cfg(test)]` module in a source file only for functions that are truly private, with no `pub`, because tests in `tests/` cannot reach them.
- When a test needs a `pub` item in a private module, make the module `pub` in `lib.rs` instead of testing the item in place.
