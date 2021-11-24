## Asynchronous

Every expression in Kopi is asynchronous. Under the hood, it's all coordinated by promises so the code looks synchronous. Imagine adding an *await* to nearly every expression in JavaScript.

    print ("Hi, " ++ input "What is your name?")

    fetch "https://google.com" | length

## Pattern Matching

Assignment and function parameters support pattern matching, and when used with *match*, become the basis for conditionals in Kopi. You can even pass named functions to match, or pass in a named tuple. This allows you to compose matches in interesting ways.

    a, b, [c] = 1, 2, [3]

    factorial (n) = match n (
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

## Object Pipelining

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

[In Progress] Functions support predicates. Used in conjunction with *map* or *match*, they filter or match like guards in other languages.

    1..10 | map n [even n] => n * n

    x = match 1.5 (
      n [n > 0] => 1
      n [n < 0] => 0
      n         => n
    )

## Literal Collections

Kopi supports literals for dictionaries, arrays, ranges (intervals), and tuples/records, and looks very similar to JSON. When collection items are on separate lines, no comma is needed.

    data = {
      "menu": {
        "title": "File"
        "items": [
          { "title": "New", value: (1, 2), "validate": 1..10 }
          { "title": "Open", value: (3, 4), "validate": "a".."z" }
        ]
      }
    }

## Collection Library

[In Progress] Kopi will come with a minimal, but comprehensive set of collection operations.

    [1, 2, 3] | append [4, 5] | insert 0 [0] | replace 0..2 ["hi"]

    { "a": 1, "b": 2 } | replace "a" "c" | update "c" (value = 0) => value + 1

## Operator Overloading

[In Progress] A small set of operators can be defined for types. This makes it easy to use types such as vectors, complex numbers, user-defined collections, and so on.

    ("a" ++ "b", [1] ++ [2])

    Vector (10, 20) + Vector (2, 3)

## Terse Syntax

As you've probably noticed, the syntax looks curiously like Haskell or Scala. This is no accident, as this family of languages are terse yet descriptive and flexible, and directly support currying and partial application.

    generateAttrString (name, value) = {
      " " ++ name ++ "='" ++ value ++ "'"
    }

## Coroutines

Internally, coroutines are simply functions that return a resolved promise, but continue running. They are useful for concurrent programming, managing state, and creating generators.

    generator = spawn () => {
      loop (exit) => {
        yield (b) => a * b
      }
    }

    send generator 5

## Code Reloading

Importing functions/values from another file is easy using the import function, which returns a record of the exported values. You can import whenever and wherever you like.

    loop () => {
      (:f, :g) = import "functions.kopi"

      print "f () = " ++ String (f x)
      input "Press ENTER to reload imports"
    }

## Traits

Traits allow you extend the functionality of a type, reusing existing code.

    extend String (Comparable) (
      compare: (this) => (that) => …
    )

[In Progress]

## Typechecking

[In Progress] Kopi will support static typechecking, which is simplified by the minimal syntax. Union types and type inference will allow you to code without needing to write type annotations. tests/typecheck.kopi shows current support for basic typechecking.

## Conveniences

String concatenation via apply. Using ++ (concatenate) for longs chains of strings and variables generates clutter. apply() is defined for strings as concat(), so you can just concatenate strings by juxtaposition.

    (indent level) "<" tag attrs ">" (char 10)

Method invocation via apply expression. Being able to call a method in standard function syntax is useful when passing to *map*, or when you only need to call one method without using a pipeline.

    '(toFixed 2) 5   is identical to   5 | toFixed 2

    1..10 | map '(toFixed 2)  # 1..10 map (n) => (n | toFixed 2)

## Error Handling

Error handling is Kopi is achieved with pattern matching function 'hasError and and 'errors. Using these, you can easily propagate multiple errors up the chain.

    makeUser (nameStr, emailStr) = {
      match (makeName nameStr, makeEmail emailStr) (
        tuple ['hasErrors tuple] => Error (message: "Can't create User: " ++ 'errors tuple)
        name, email              => Person (name: name, email: email)
      )
    }