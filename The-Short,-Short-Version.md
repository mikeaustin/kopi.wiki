In Kopi, there are no keywords, just curried functions and pattern matching. Conditions are done using **_match_**, and repetitions is done using **_loop_**. Tuples and records are unified with field names. Function parameters can have default values, and collection literals can be separated by newlines without a trailing comma. Functions can have predicates, used with **_match_** as guards, and with **_map_** as a filter. Co-routines can be started with **_spawn_**, which receive and return values via **_yield_**.

Everything in Kopi is immutable and asynchronous. You can create 'state' by using loops or recursion, or by using coroutines. Everything is coordinated by promises and waiting for them, so the syntax looks synchronous.

## Syntax

    Syntax             Description
    —————————————————— ————————————————————————————————————————
    a, b = 1, 2        Assignment (Pattern matching)
    f (x) = x * x      Function definition
    print "hello"      Function application
    print (1 + 2)      Expression parentheses
    print $ 1 + 2      Low precedence application operator
    "ab" ++ "cd"       Concatenation operator
    tuple.0            Tuple field access by index
    tuple.field        Tuple/record field access by name
    array.(index)      Array element access by index - range (0..2) for a slice, tuple (0, 2) for picking
    dict.(key)         Dictionary element access by key
    "a" | succ 2       Method pipe application
    '(succ 2) "a"      Method function application
    { print 5 }        Block (multiple expressions)

## Types

    Literal            Type          Fields and Methods
    —————————————————— ————————————— ————————————————————————————————————————————————————————————————————————————————
    1  -2.5  3.14      Number        +  -  *  /  %  ==  !=  <  <= > >=  succ  apply
    "hello, world"     String        ++  ==  !=  <  <=  >  >=  .()  size  succ  apply  split  trim
    true  false        Boolean       ==  !=  !
    1, "abc", ()       Tuple         .N  map  product
    (x) => x * x       Function
    1..5  "a".."b"     Range         .from  .to  .by  toArray  emptyValue  apply
    (a: 1, b: "x")     Record        .field  map  product
    [1, 2, 3]          Array         ++  size  emptyValue  append  join
    { "key": 1 }       Dictionary    ==  set  get  update    Can set keys dynamically with  { (key): val }
    Vector [1, 2]      Vector        +  *  .()  size  sum  length
    Enum (Sun: 0, …)   Enumerator    iterator  emptyValue  first  last
    'abc  '(+ 1)       ASTNode       apply
                       @Iterable     each  map  flatMap  reduce  find splitOn  splitEvery  count
                       @Numeric      floor  ceil  abs  log  exp  round  sqrt  sin  cos  tan
    
## Functions

    Function           Example
    —————————————————— ————————————————————————————————————————————————————————————————————————————————
    import file        :ul, :li = import "html.kopi"
    export rec         export (
                         func: (x) => x * x
                       )
    match val fns      factorial (n) = match n (
                         0 => 1
                         n => n * factorial (n - 1)
                       )
    loop fn            loop (x = 1) => match x (
                         n [n == 5] => break n
                         _          => x + 1
                       )
    extend type fns    extend Number (
                         add: (this) => (that) => this + that
                       )
    read file          read "book.txt"
    fetch              fetch "https://google.com"
    sleep secs         sleep 0.5
    spawn              spawn () => {
                         sleep 1
    yield fn             result = yield (x) => x * x
                       }
    send co data       send squares 5

## Conveniences

    Syntax                 Description
    —————————————————————— —————————————————————————————————————————————————————————————————————
    "foo" bar "baz"        String application is concatenation (++)
    10 ft + 2 in           Number application can be used for units (ft 10)
    1..10 2                Range application is used to indicate the "by" value
    '(_toFixed 2) 5        ApplyExpression or Identifier AST node application invokes methods
    a, b | map add         Iterate over multiple collections using tuple's map method

## Examples

    1..10 | map n ['even n] => n * n

    1..5, "a".."z" | map (n, c) => String n ++ c

    1..3 | flatMap (a) => (1..3 | map (b) => a * b)


    factorial (n) = {
      loop (n = n, acc = 1) => match n (
        0 => break acc
        n => (n - 1, acc * n)
      )
    }


    words = "abc def ghi abc def abc"

    print $ words | split " " | reduce {} $ (counts, word) => {
      counts | update word $ (count = 0) => count + 1
    }


    Point = type (x: Int, y: Int)
    point = Point (x: 1, y: 1)

    extend Point (
      length: (:x, :y) => () => (x * x + y * y) | sqrt
    )

    print $ point | length


    coroutine = spawn () => {
      loop (x = 1) => {
        yield (x) => match x (
          n => n * n
        )
        x + 1
      }
    }

    send coroutine 5


    documentTree = (
      html () [
        text "Hello"
        ul (id: "id", class: "class") [
          li (class: "item") [text 1]
          li (class: "item") [text 2]
        ]
      ]
    )