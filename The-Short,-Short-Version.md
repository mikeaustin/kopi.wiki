## Syntax

    <pattern> = <expression>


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
