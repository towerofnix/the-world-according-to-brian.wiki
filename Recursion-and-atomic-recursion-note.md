*See: https://scratcharchive.asun.co/forums/viewtopic.php?pid=376982#p376982*

> **soupoftomato wrote:**
>
> I put the block I was working on in the blocks scripts and it gave me a giant error, I had to open task manager.
>
> I probably should've known not to do that.

No, that was basically a good idea -- it's called recursion and it's a very versatile programming technique.  But:

1.  It's a really good idea to make sure the "Atomic" box at the top of the Block Editor is *not* checked while you're debugging a recursive script.  That ensures that you can stop your runaway block with the stop sign.

2.  To make recursion work, there has to be a "base case": some small version of the problem for which the recursive invocation is unnecessary.  For example, the factorial function (multiply all the integers from 1 to N together) can be defined recursively as factorial(N)=N*factorial(N-1), but you can't just say that formula and leave it at that.  You have to say factorial(0)=1, and the formula is used only for N>0 (so in Scratch you'd use an IF/ELSE block).

I'm going to get around to a tutorial on recursion eventually.
