## Syntax

    <statement> = <pattern> "=" <expression>
    <expression> = <apply-expression>
    function arg [, arg]*
    pattern = <

    a, b = 1, 2        Assignment (Pattern matching)
    print "hello"      Function application
    tuple.0            Tuple field access
    array.(n)          Element access   array.(0..2)  array.(0, 2)
    "a" | succ 2       Method application
    "ab" ++ "cd"       Concatenation operator
    1..5  "a".."b"     Range operator

## Types

    1  -2.5  3.14      Number      +  -  *  /  %  ==  !=  <  <= > >=  succ  apply (units)
    "hello, world"     String      ++  ==  !=  <  <=  >  >=  .()  size  succ  apply (concat)  split  trim
    true  false        Boolean     ==  !=  !
    (x) => x * x       Function
    1..5  "a".."b"     Range       .from  .to  .by  toArray  emptyValue  apply (by)
    1, "abc", ()       Tuple       .N  map  product
    (a: 1, b: "x")     Record      .field  map  product
    [1, 2, 3]          Array       ++  size  emptyValue  append  join
    { "key": 1 }       Dictionary  ==  set  get  update
    'abc  '(+ 1)       ASTNode     apply
                       @Iterable   each  map  flatMap  reduce  find splitOn  splitEvery  count
                       @Numeric    floor  ceil  abs  log  exp  round  sqrt  sin  cos  tan

## Functions

    match           factorial (n) = match n (
                      0 => 1
                      n => n * factorial (n - 1)
                    )