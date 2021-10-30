## No Keywords

Functionality is driven by functions and patterns.

    factorial n = match n (
      0 => 1
      n => n * factorial (n - 1)
    )

## Predicate Functions

All functions support predicates, or guards.

    1..10 | map n [even n] => n * n
