### String pattern

    "Hello, {name}" => ("greeting", name)

### Range pattern

    1..18  => "child"

### Record pattern

    html:, :body: = import "html.kopi"

### Or pattern

    1 | 2 | 3 => "In the range 1 to 3"

### Better array element parsing

    Currently need to () many elements

### User data types

    Person = Person (name: String, age: Int)

    Person (name:, age:)  => "Point"

### Support for BigInt

### Static typing
