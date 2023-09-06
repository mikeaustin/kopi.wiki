## Syntax

### Pattern Matching

    x = 1
    a, [b] = 1, [2]
    f (a, b) (c) = a * b + c
    1..5 | map (n) [even n] => n * n

    Point = type (x: Number, y: Number)
    point = Point (x: 10, y: 20)

### Functions

    f (1, 2) 3

### Types

    <top>       Any
    <bottom>    None
    ()          Unit
    3.14        Number
    "hi"        String
    1, "x"      Tuple
    (x: 1)      Record
    [1, 2]      Array
    {"a": 2}    Dict
    1..5        Range
    'bold       ASTNode
    { code }    Block

### Patterns

    x      Identifier
    3.14   Number
    "hi"   String
    1 | 2  Union
    Foo x  Constructor

## Features

### No Keywords

There are no keywords in Kopi - only functions and pattern matching. It's made possible by the power of predicate, curried functions and multi-line tuples with named elements. Here are a few examples:

    match value (
      0 => 1
      n => n
    )

    extend String (
      capitalize: (this) => () => ...
    )

The above code could be rewritten as the following, but it's much more difficult to read:

    (match value) ((0 => 1), (n => n))

    extend String (caplitalize: (this) => () => ...)

'yield' is also just a function, which takes a function of `input => output`. It waits for a message sent with 'send'.

    loop = (requests) => {
      yield value => value * value
    }

### Immutable

There's no such thing as variable re-assignment in Kopi. If you introduce a variable with the same name, even in the same scope, it shadows the previous value. If you have some data, this means it's never going to change from beneath your feet. This makes reasoning about code so much easier, and makes testing simple. You can create state by either recursing (like most functional languages), or by creating a coroutine and sending set and get messages.

    x = 1
    f = () => x
    x = 2
    print $ f ()  # Prints '1'

Use recursion to loop. You'll find after a while it's easier to read that with named 'break' statements in some languages, for example.

    loop = (x) => {
      print x
      loop (x + 1)
    }
    loop 1

### Async

Kopi is 100% asynchronous, which means that every expression is 'await'ed for its promise to resolve. This allows you to write code without having to think about 'await', Promise.all(), and using other async mechanisms. For example, this waits for user input from the console, then prints prints a message:

    print $ "Hello, " ++ (input "What's your name?")

    print $ fetch "https://google.com" | length

Tuple and array elements are async *and* concurrent, meaning they are evaluated without blocking each other. They are discussed more below.

### Tuples

A tuple represents a fixed size ordered list of homogeneous elements, separated by commas or newlines depending on the context. Tuple elements can be accessed by .<n> index syntax, or by .<name> syntax if the element is named. Multi-line tuples beginning with a "(" and a "newline" are separated by newlines, and are useful for passing multiple function as an argument. Tuple elements may be named, allowing for record-line syntax, but named elements must come after any non-named elements.

    (1, y: 2).0 == 1
    (x: 1, y: 2).0 == 1

    a, b, c = 1, "foo", 1..5
    x, y = (x: 1, y: 2)

    functions = (
      greet: (who) => "Hello, " ++ who
      wave: (who) => "Waves at " ++ who
    )

    1..5, "a".."z" | map (n, c) => n, c

Tuple elements are evaluated concurrently, so that multiple 'sleep's or 'fetch'es can be done independently of each other. When a tuple element is accessed via indexing or pattern matching, it waits for the value to be resolved. You don't even need to think about 'await's or Promise.all().

    a, b = (fetch "https://google.com"), (fetch "https://bing.com")

### Matching

A core feature of Kopi is pattern matching functions, and the ability to pass them around to function like "match". "match" is not a keyword or special syntax - it's just a normal function that takes a value and a tuple of functions as arguments. Match iterates through each function and check's to see any of the parameters match the value, and then invokes and returns that function.

    match ("print", 5) (
      "print", value => print value
      "goto", line   => ...
    )

    factorial = n => match n (
      0 => 1
      n => n * (factorial n - 1)
    )

You can also pass named functions as functions to "match", which affords some interesting techniques. This will test the first function, 'f', and invoke and return its results if it matches. It will then test the next, anonymous function.

    f = 0 => "Zero"
    g = n => match n (
      f
      n => "Nonzero"
    )

### Coroutines

Coroutines allow you to execute code concurrently, which means some code could be waiting for input while other code could be doing something else. Waiting for input doesn't block other code. You can add state by simply calling loop recursively with an incremented value for example:

    coroutine = spawn () => {
      loop = (n) => {
        print n
        loop (n + 1)
      }
      loop 1
    }

Coroutines can also receive messages and return a value. 'yield' waits until it receives a message sent by a 'send' call, then multiplies the argument by its own state 'n' value. Each time you send a message to it, you'll get larger and larger values.

    coroutine = spawn () => {
      loop = (n) => {
        yield value => value * n
        loop (n + 1)
      }
      loop 1
    }

    send coroutine 5  # 5
    send coroutine 5  # 10

You can also 'sleep' in a coroutine, or anywhere really, for a specified number of seconds.

### Extension Methods

Since Kopi is running inside JavaScript, it does support OO polymorphism. However, methods are defined externally and lexically scoped. Under the hood, there's simply a variable called 'methods', which contain a map of types and their methods. In this way, methods are simply functions that are polymorphic on the object argument.

    extend String (
      greet: (this) => () => "Hello, " ++ this ++ "."
    )

    print $ "Joe" | greet

If you introduce a new scope, you can override or add methods to a type without conflict. After this block is executed, String's 'greet' will return to its previous implementation.

    {
      extend String (
        greet: (this) => () => "Welcome, " ++ this ++ "."
      )

      print $ "Joe" | greet
    }

### Operator Overloading

Writing vectorA.add(vectorB) in Java or JavaScript can make the code hard to read. Operator overloading simply means basic math operators are available for user data types.

    vecA, vecB = (Vector 1, 2), (Vector 2, 3)
    print (vecA + vecB | length | toFixed 3)

## PEGjs Grammar

This is the entire grammar for Kopi. There are no keywords or special syntax, so it's fairly simple.

```
Block
  = Newline* head:Statement? tail:(Newline+ Statement)* Newline*

Statement
  = Assignment
  / Expression

Assignment
  = pattern:AssignmentPattern _ "=" _ expr:Expression

Expression
  = LowPrecedenceApplyExpression

LowPrecedenceApplyExpression
  = head:PipeExpression tail:(_ "$" _ PipeExpression)*

PipeExpression
  = head:ConcatinationExpression tail:(_ "|" _ ConcatinationExpression)*

ConcatinationExpression
  = head:ApplyExpression tail:(_ "++" _ Expression)*

ApplyExpression
  = expr:FunctionExpression args:(_ FunctionExpression)*
  / expr:("+" / "-" / "*" / "/" / "%") args:(_ FunctionExpression)*

NoFunctionApplyExpression
  = expr:TupleExpression args:(_ TupleExpression)*
  / expr:("+" / "-" / "*" / "/" / "%") args:(_ TupleExpression)*

FunctionExpression
  = "()" _ "=>" _ expr:Expression
  / params:Pattern _ "=>" _ expr:Expression
  / TupleExpression

TupleExpression
  = "()"
  / headName:((Identifier ":") _ NewlineTupleExpression)
    tailNames:(_ "," _ (Identifier ":") _ NewlineTupleExpression)*
  / head:NewlineTupleExpression
    tail:(_ "," _ !(Identifier ":") NewlineTupleExpression)*
    tailNames:(_ "," _ (Identifier ":") _ NewlineTupleExpression)*

NewlineTupleExpression
  = "("
      _ exprsNames:(Newline+ (_ Identifier ":" _) Expression)+ Newline+ _
    ")"
  / "("
       _ exprs:(Newline+ !(_ Identifier ":" _) Expression)+
       exprsNames:(Newline+ (_ Identifier ":" _) Expression)* Newline+ _
    ")"
  / ArrayExpression

ArrayExpression
  = "[" _ head:OperatorExpression tail:(_ "," _ OperatorExpression)* _ "]"
  / "["
       _ exprs:(Newline+ Expression)+ Newline+ _
    "]"
  / OperatorExpression

OperatorExpression
  = EqualityExpression

EqualityExpression
  = head:AddExpression tail:(_ ("==" / "!=" / "<=" / ">=" / "<" / ">") _ AddExpression)*

AddExpression
  = head:MultiplyExpression tail:(_ ("+" / "-") _ MultiplyExpression)*

MultiplyExpression
  = head:RangeExpression tail:(_ ("*" / "/" / "%") _ RangeExpression)*

RangeExpression
  = from:MemberExpression _ ".." _ to:MemberExpression
  / MemberExpression

MemberExpression
  = head:PrimaryExpression tail:("." (Identifier / NumericLiteral))*

PrimaryExpression
  = _ "(" _ expr:Expression _ ")"
  / _ "{" _ block:Block _ "}"
  / NumericLiteral
  / StringLiteral
  / AstLiteral
  / Identifier

AssignmentPattern
  = AssignmentTuplePattern

AssignmentTuplePattern
  = head:AssignmentPrimaryPattern tail:("," _ AssignmentPrimaryPattern)+
  / AssignmentPrimaryPattern

AssignmentPrimaryPattern
  = AssignmentFunctionPattern
  / AssignmentNumericLiteralPattern
  / AssignmentIdentifierPattern

AssignmentNumericLiteralPattern
  = number:NumericLiteral

AssignmentIdentifierPattern
  = ident:Identifier

AssignmentFunctionPattern
  = ident:Identifier _ params:AssignmentPattern

Pattern
  = pattern:TuplePattern predicate:(_ "@" _ NoFunctionApplyExpression)?

TuplePattern
  = head:PrimaryPattern tail:(_ "," _ PrimaryPattern)+
  / PrimaryPattern

PrimaryPattern
  = _ "(" pattern:Pattern ")"
  / NumericLiteralPattern
  / StringLiteralPattern
  / BooleanPattern
  / IdentifierPattern

NumericLiteralPattern
  = number:NumericLiteral

StringLiteralPattern
  = string:StringLiteral

BooleanPattern
  = value:("true" / "false")

IdentifierPattern
  = ident:Identifier init:(_ "=" _ PrimaryExpression)?

Identifier
  = _ name:([_a-zA-Z][_a-zA-Z0-9]*) _

NumericLiteral "number"
  = _ value:([0-9]+ ("." !"." [0-9]+)?) _

StringLiteral "string"
  = _ "\"" value:[^"]* "\"" _

AstLiteral
  = "'("
      exprs:(Newline+ Expression)+ Newline+
    ")"
  / "'" "(" expr:Statement ")"
  / "'" ident:Identifier

_
  = Whitespace*

Whitespace "whitespace"
  = [ \t]

Comment "comment"
  = "#" (!Newline .)*

Newline "newline"
  = Comment? [\n\r]
```
