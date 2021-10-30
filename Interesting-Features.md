## No Keywords

There are no keywords or special forms other than functions and pattern matching. Below passes a tuple of functions to *match*.

    factorial n = match n (
      0 => 1
      n => n * factorial (n - 1)
    )

## Predicate Functions

All functions support predicates. Used in conjunction with *map* or *match*, they filter or match like guards in other languages.

    1..10 | map n [even n] => n * n
