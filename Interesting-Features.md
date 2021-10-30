## Asynchronous

Every expression in Kopi is asynchronous. Under the hood, it's all coordinated by promises so the code looks synchronous. Imagine adding an *await* to nearly every expression in JavaScript.

    print ("Hi, " ++ input "What is your name?")

    fetch "https://google.com" | length

## Pattern Matching

Assignment and function parameters support pattern matching, and when used with *match*, become the basis for conditionals in Kopi. You can even pass named functions to match, or pass in a named tuple. This allows you to compose matches in interesting ways.

    a, b, [c] = 1, 2, [3]

    factorial n = match n (
      0 => 1
      n => n * factorial (n - 1)
    )

    match (f, g)

## Tuples and Records

Tuples and records are unified, and support default values. They are often used as the argument to a function.

    person = ("Joe", age: 30)
    person = (name: "Joe", age: 30)

    peron.0, person.1
    :name, :age = person

## Tuple Operations

Tuples provide operations to map over multiple collection in parallel (like zip), or perform a cartesian product.

    1..5, "a.."z" | map (n, c) => String n ++ c

    1..2, 3..4 | product (a, b) => a * b

## Object Piping

Pipes allow you to string together operations in a clean, simple way. Pipe methods can be defined with extension methods, described below. Methods can also be called with the *'(method arg)* syntax when you don't need chaining.

    print $ "abcaba" | split "" | _reduce {:} $ (a, c) => {
      a | update c $ (n = 0) => n + 1
    }

## Extension Methods

Method are defined externally so there is no monkey patching – they are scoped lexically. Any accessible type can be extended.

    extend Point (
      length: (:x, :y) => () => (x * x + y * y) | sqrt
    )

    Point (10, 20) | length

## Predicate Functions

All functions support predicates. Used in conjunction with *map* or *match*, they filter or match like guards in other languages.

    1..10 | map n [even n] => n * n

## Operator Overloading

## Literal Collections

Kopi supports literals for dictionaries, arrays, and tuples/records, and looks very similar to JSON. When collection items are on separate lines, no comma is needed.

    data = {
      "menu": {
        "title": "File"
        "items": [
          { "title": "New", value: (1, 2, 3), "onclick": "CreateNewDoc()" }
          { "title": "Open", value: (4, 5, 6), "onclick": "OpenDoc()" }
        ]
      }
    }

## Collection Library

[In Progress] Kopi will come with a minimal, but comprehensive set of collection operations.

    [1, 2, 3] | append [4, 5] | insert 0 [0] | replace 0..2 ["hi"]

    { "a": 1, "b": 2 } | replace "a" "c" | update "c" (value = 0) => value + 1
