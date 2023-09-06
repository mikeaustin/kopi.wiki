# Installing and running

    git clone https://github.com/mikeaustin/kopi.git
    cd kopi/packages/kopi
    npm install
    npm start test/basics.kopi (or any other file)
    npm start (run the REPL)

You can also go to https://mike-austin.com/kopi to experiment with Kopi in a browser

# Getting started with Kopi

## Introduction

Kopi is an experiment in designing a languages with no keywords, having no mutation, and being completely async.

### 100% async

Wait, what? How can everything be async and not be a complete mess? Simple - it's async, but coordinated entirely by promises, values that wait to be resolved. Think of a train track with multiple trains on the same track. They can move independently between each other, front to back, but they are all bound to the same path. They can't crash into each other or jump over each other to change positions. This allows you to do things like fetch data or prompt for input, while still having the feel of a synchronous flow.

### No keywords

No keywords? How do you even write "if" conditions, or "switch" or write "for" loops? Simple - a whole lot can be done with just pattern matching (assignment) and functions. Loops? Recursion. "switch"? A tuple of functions. If statements? Function pattern matching with guards. Even 'let' is just a function, which immediately applies it's argument, which is a function. The function can have default arguments, so behaves like other languages' 'let' syntax, but again, it's just a function.

### No mutation

In many functional languages, such as Haskell, there is no variable re-assignment. You can't just set a variable to another value, or update a dictionary and have other code pointing to it read new values from it. There has been a movement in JavaScript, and in other non-functional languages to avoid mutation. Mutability makes reasoning about and debugging code more difficult, and sometimes makes testing impossible or very difficult. How do you actually change values then? Simple - you use recursion. Or, you use co-routines (described later) to store values that can be updated and read.

## First examples

### The basics

Let's start off by showing how being async can simplify you code:

    "Hi, " ++ input "What's your name?" ++ "."

This will ask you for your name, then print "Hi, <your name>". Dead simple. It actually feels too simple right? Like it's really just blocking synchronously. But is is all asynchronous - behind the scenes, every expression is "await"ed, waiting for a promise to be resolved. Let's try another:

    (sleep 1) + (sleep 1)

Sleep returns it's argument, but only after it has slept (paused) for that amount of time in seconds. In this case, the first one waits 1 second, then returns 1. Then the argument to "+" is evaluated and it also sleeps for a second. Once that finishes, "+" can add the two values, resulting in "2".

### Concurrency

Ok, asynchronous coding in what looks like synchronous code is nice, but how do we make use of concurrency? Asynchronous is synonymous with concurrency (doing multiple, but not always parallel, things at a time). Again, simple - use a tuple or an array:

    t = (sleep 5), (sleep 5)
    t

Expressions in a tuple or an array are evaluated concurrently. That's possible because Kopi data is immutable, so you don't need to worry about things colliding with other things. They each do their thing, and (eventually) resolve a value. If you enter the code above, you'll see that "t" is a tuple of promises (they're not done sleeping). If you try to access a tuple with "t.0", for example, it will wait until that promise is resolved. Also, if you "print" a tuple, it waits for all promises to be resolved. In this case, it will wait 5 seconds (because tuple elements run concurrently) before displaying a tuple of (5, 5).

### Coroutines

Kopi also supports co-routines. In many languages, co-routines (a.k.a. lightweight/green/user threads) allow code to be executed concurrently, meaning doing different things at once. It's an illusion, since it's all done in on one CPU core, but if one co-routine waits for input for example, another could be doing other work like reading a file. In Kopi, co-routines are simply functions that return a promise immediately, but continue running. In this sense, a co-routine is nothing special, just a train that switches to a different track, all alone by itself.

Here's a boring little co-routine that receives a value, and returns its square (value multiplied by itself):

    square = spawn () => {
      yield x => x * x
    }

    print (send square 5)

This will print '25'. Normally you'd just write a square function instead of this convoluted co-routine, but this shows a few things. When the coroutine starts, it first 'yield's and waits for a message from a 'send'. After the first 'send' is called, there's nothing else for the co-routine to do. That's no fun - let's keep it alive:

    square = spawn () => {
      loop => () => {
        yield x => x * x
        loop ()
      }
      loop ()
    }

    print (send square 5)
    print (send square 10)

Now the co-routine recursively calls itself after squaring its message (the argument to the function passed to yield). You'll see '25' and '100' printed as the result of running this code. You can do anything between yield and loop (), such as perform calculations, read a file, or download content from the Internet. 'send' won't return until the function passed to yield has finished (resolved a promise). As you can see, coroutines allow you run code, repeatedly, in its own little world. By sending messages, you can interact with this world. In fact, it's one way to create "state" in an immutable (no re-assignment) language like Kopi. Let's take the example further:

    evens = spawn () => {
      loop => (x) => {
        yield _ => x
        loop (x + 2)
      }
      loop 0
    }

    print (send square ())
    print (send square ())

What we've done here is create a 'generator', a co-routine that doesn't receive and return values - it only returns them. The '\_' by the way is just a variable name indicating we don't care what was sent, if a value were sent. We could use 'x', or 'foo', but '\_' is commonly used for this purpose. If you notice, we now have state! On each call, we get a different value back from 'send'. So co-routines allow code to be executed concurrently, and an artifact of that is that the concept of state emerges. Fun stuff! Take a look at Erlang for similar functionality.

## More examples

Ok, enough with the async stuff. What are some other things that Kopi can do? Well, I'm glad you asked! Here's a few examples:

This prints only even numbers. Functions have predicates/guards that can allow functions such as map to also filter:

    print $ 1..5 | map n [even n] => n * n

This prints 1.00, 2.00, and so on - showing method calling shorthand syntax (an astnode is a function):

    print $ 1..5 | map '(toFixed 2)   _shorthand for_   map x => (x | toFixed 2)

This prints (1, "a"), (2, "b"), and so on – iterating over each collection in a tuple in parallel:

    print $ 1..5, "a".."z" | map (n, c) => n, c

Another example of function predicates/guards:

    print $ match 1 (
      n @ n + 1 == 1 => "Zero"
      n @ n + 1 == 2 => "One"
      _              => "Unknown"
    )

This prints 'One', since 1 + 1 == 2. Any expression that returns a boolean value can be used as a predicate.

## Language basics

Now on to a more formal description of the language.

### Literals

    1  2  3         Number (integer, floating point coming soon)
    "hi"  "x"       String
    true  false     Boolean
    1..5. "a".."b"  Range
    1, "x", ()      Tuple
    (x: 1, y: 2)    Record (Tuple with fields names)
    [1, 2, 3]       Array
    'x  '(+ 1)      ASTNode

### Patterns

Pattern matching and destructuring allows you to bind values to variables. You can use it to do simple assignment, or extract values from complex, recursive data.

    a = 1                  Assign a value
    a, b = 1, 2            Assign multiple values
    a, b = b, a            Swap values
    a, (b, c) = 1, (2, 3)  Assign recursively

    a, b => a + b          Function parameters are patterns
    1, 2 => "Five"         1, 2 is a tuple literal number pattern, useful with 'match'
    "set", value => ...    Patterns allow you to match on some elements, while binding other

### Functions

A function is simply an abstraction, a delayed computation. You pass it values, and you get value(s) back. Kopi data structures are immutable, but some functions are 'impure', such as 'random', 'print', and as you saw, generators, since they can return a different value for each call.

    f = x => x + 1       A function that adds one to its argument
    g = x => y => x + y  A curried function, useful for building up functionality
    f 5                  Function application
    g 1 2                Curried function application, same as ((g 1) 2)
    f = (x, y) => x + y  Destructure a tuple, which looks very much like a function in JavaScript
    f (1, 2)             Parenthesis around tuples is not required, but sometimes makes it clearer
