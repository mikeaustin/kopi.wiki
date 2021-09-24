# Getting started with Kopi

Kopi is an experiment in designing a languages with no keywords, having no mutation, and being completely async.

Wait, what? How can everything be async and not be a complete mess? Simple - it's async, but coordinated entirely by Promises. Think of a train track with multiple trains on the same track. They can move independently between each other, front to back, but are bound to the same path. They can't crash into each other or change positions. This allows you to do things like fetch data or prompt for input, while still having the feel of a synchronous flow.

No keywords? How do you even write "if" conditions, or "switch" or write "for" loops? Simple - a whole lot can be done with just pattern matching (assignment) and functions. Loops? Recursion. "switch"? A tuple of functions. If statements? Function pattern matching with guards.

Let's start off by showing how being async can simplify you code:

    "Hi, " ++ input "What's your name?" ++ "."

This will ask you for your name, then print "Hi, <your name>". Dead simple. It actually feels too simple right? Like it's really just blocking synchronously. But is is all asynchronous - behind the scenes, every expression is "await"ed, waiting for a Promise to resolve. Let's try another:

    (sleep 1) + (sleep 1)

Sleep returns the same number given as an argument, but only after it has slept (paused) for that amount of time in seconds. In this case, the first one waits 1 second, then returns 1. Then the argument to + is evaluated and it also sleeps for a second. Once that finished, + can add the two values, resulting in "2". 

Ok, asynchronous coding in what looks like synchronous code is nice, but how do we do things concurrently? Again, simple - use a tuple or an array:

    t = (sleep 5), (sleep 5)
    t

Expressions in a tuple or an array are done concurrently. It's possible because Kopi data is immutable, so you don't need to worry about things colliding with other things. They each do their thing, and (eventually) return a value. If you enter the code above, you'll see t is a tuple of promises (they're not done sleeping). If you try to access a tuple with "t.0", for example, it will wait until that promise is resolved. Also, if you "print" a tuple, it waits for all promises to be resolved.


Other stuff...



    print $ 1..10 | map n @ even n => n * n

asdf

    testGuard = n => match n (
      n @ n + x == 1 => "Zero"
      n @ n + x == 2 => "One"
      _              => "Unknown"
    )



## No keywords

It's not actually that difficult. 'match', 'let', 