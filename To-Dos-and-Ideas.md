### Tuple field access

    ("foo": 1, bar: 2).foo

### Literal Immutable Map

    dict = %{1: "One", 2: "Two"}

### String pattern

    "Hello, {name}." => ("greeting", name)

### Range pattern

    1..18  => "child"

### Record pattern (Partially implemented)

    :html, :body = import "html.kopi"

### ASTNode pattern

    'set, newValue => loop (newValue)

### Or pattern

    1 | 2 | 3 => "In the range 1 to 3"

### String interpolation

    print "Hello, {name}."

### Better array element parsing

    Currently need to () many elements

### User data types

    Person = Person (name: String, age: Int)

    Person (:name:, :age)  => "Hello, {name}."

### Array indexing and slicing

### Support for BigInt

### Static typing

### Infinite recursion

### Function precedence

### Coroutine blocking (value, promise) queue

    Allow multiple coroutines to send a message to another, which may be blocked (working, sleeping).
    When a coroutine sends, a queue of [promise, promise] is created, one to send message, one to reply.

### Browser support

### Node canvas support

### JavaScript interop
