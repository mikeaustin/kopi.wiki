## Syntax

    Example            Description
    ================== ========================================
    a, b = 1, 2        Assignment (Pattern matching)
    f x = x * x        Function definition
    print "hello"      Function application
    print (1 + 2)      Expression parentheses
    print $ 1 + 2      Low precedence application operator
    tuple.0            Tuple field access by index
    tuple.field        Tuple field access by name
    array.(index)      Array element access by index
    array.(0..2)       Array element access by range (slice)
    array.(0, 2)       Array element access by tuple (pick)
    dict.(key)         Dictionary element access by key
    dict.(a, b)        ?
    "a" | succ 2       Method application
    "ab" ++ "cd"       Concatenation operator

## Types

    Example            Type          Fields and Methods
    ================== ============= ================================================================================
    1  -2.5  3.14      Number        +  -  *  /  %  ==  !=  <  <= > >=  succ  apply (units)
    "hello, world"     String        ++  ==  !=  <  <=  >  >=  .()  size  succ  apply (concat)  split  trim
    true  false        Boolean       ==  !=  !
    (x) => x * x       Function
    1..5  "a".."b"     Range         .from  .to  .by  toArray  emptyValue  apply (by)
    1, "abc", ()       Tuple         .N  map  product
    (a: 1, b: "x")     Record        .field  map  product
    [1, 2, 3]          Array         ++  size  emptyValue  append  join
    { "key": 1 }       Dictionary    ==  set  get  update
    Vector [1, 2]      Vector        +  *  .()  size  sum  length
    'abc  '(+ 1)       ASTNode       apply
                       @Iterable     each  map  flatMap  reduce  find splitOn  splitEvery  count
                       @Numeric      floor  ceil  abs  log  exp  round  sqrt  sin  cos  tan

    { (key): val }
     
## Functions

    Function           Example
    ================== ================================================================================
    import file        :ul, :li = import "html.kopi"
    export rec         export (
                         func: (x) => x * x
                       )
    match val fns      factorial (n) = match n (
                         0 => 1
                         n => n * factorial (n - 1)
                       )
    loop fn            loop (x = 1) => {
                         print x  # break
                         x + 1
                       }
    read file          read "book.txt"
    fetch              fetch "https://google.com"
    spawn              spawn () => print "hello"
    yield fn           result = yield (x) => x * x
