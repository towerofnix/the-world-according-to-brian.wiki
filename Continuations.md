*See: https://scratcharchive.asun.co/forums/viewtopic.php?pid=952305#p952305*

**<u>Today's vocabulary word</u>**

In the script

![cont001](http://byob.berkeley.edu/cont001.png)

we say the ***continuation*** of the block

![cont002](http://byob.berkeley.edu/cont002.png)

is the script

![cont003](http://byob.berkeley.edu/cont003.png)

The continuation means "what is left to do once we compute this result?"  Similarly, the continuation of the block

![cont004](http://byob.berkeley.edu/cont004.png)

is the script

![cont005](http://byob.berkeley.edu/cont005.png)

Note that the continuation of a reporter block is a script with one input, whereas the continuation of a command block is a script with no inputs.

**<u>Today's new Snap! feature</u>**

CALL / RUN ___ WITH CURRENT CONTINUATION calls or runs its input (which must be a script with one input) with the CALL / RUN...CONTINUATION block's continuation as its input value.  Here's how you'd use it (if only we had lists):

![mult](http://byob.berkeley.edu/mult.gif)

---

*See: https://scratcharchive.asun.co/forums/viewtopic.php?pid=954050#p954050*

> **Jens wrote:**
>
> But then when Brian finally (gave in) agreed and we came up with a design we both found cool and I got it work I suddenly didn't like it anymore myself, haha!

I hate when this happens!  This isn't the first time that each of us has convinced the other about something, and then we *really* don't know what to do.

For the record, here's what Jens's upvar version looks like (mocked up in BYOB):

![letcc](http://byob.berkeley.edu/letcc.png)

So for example if you do this:

![letex1](http://byob.berkeley.edu/letex1.png)

you are saving the continuation in variable FOO and reporting 5 from the with/do block, so Alonzo says 7 and moves 10 steps.  Then if, later, you do

![letex2](http://byob.berkeley.edu/letex2.png)

you are saying to report 30 from the with/do block, and so Alonzo says 32 and moves 10 steps.

This upvar notation is the BYOBified version of something that's also in the literature under the name "let/cc" -- an alternative version of call/cc as a special form, to avoid the confusing fact that there are three different procedures involved with call/cc: (1) call/cc itself, (2) its input, and (3) the continuation that it creates.  Let/cc is a special form, and instead of a procedure as input it just takes a body (a script, in BYOB), so the only procedure you have to think about is the continuation itself.

The easiest application of continuations to understand is probably nonlocal exit.  In those other languages you can say things like

```
forever {
   ...
   if (something) break;
   ...
}
```

where "break" means "get me out of the innermost loop."  To do this with let/cc you'd say

![breakex](http://byob.berkeley.edu/breakex.png)

In this simple case, you wouldn't even need the BREAK variable; you could just drag CURRENT CONTINUATION into the RUN block.  But this technique even allows something those other languages can't do, which is nested loops with a separate break command (with a different name) for each loop, so you can exit from as many as you want.

Here's the run/cc equivalent.  It isn't really very different, except that it needs an explicit lambda:

![runccex](http://byob.berkeley.edu/runccex.png)

PS Oops I messed up; "continuation" and "current continuation" in the last picture are supposed to be the same -- it doesn't matter which name you use.
