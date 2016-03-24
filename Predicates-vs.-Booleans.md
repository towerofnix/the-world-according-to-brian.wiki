*See: http://scratchforums.blob8108.net/forums/viewtopic.php?pid=377804#p377804*

> **Lucario621 wrote:**
>
> What's the difference between a boolean and a predicate?

I'm glad you asked; this is an important question.

A Boolean (if you type that word into MS Word it'll be auto-capitalized, because they're named after George Boole, the mathematician who worked out the rules about them ![:)](http://scratchforums.blob8108.net/forums/img/smilies/smile.png) ) is TRUE or FALSE. That's it; there are only two Boolean values.

A predicate is a _function_ -- a reporter, in Scratch -- that reports a Boolean answer. So things like = and < and > and CONTAINS and TOUCHING? are predicates.

Scratch sort of handwaves about this, because until you can make your own blocks it isn't so important. But the distinction has been there all along.

The hexagonal input in IF (and IFELSE) takes a Boolean value, because IF just looks at it once, right at the beginning, to decide whether to run its script (or which script to run, for IFELSE).

But the hexagonal inputs in FOREVER IF, REPEAT UNTIL, and WAIT UNTIL all need predicates, not Booleans, as inputs, because they are going to re-evaluate the predicate many times. A single, fixed, true/false input value would be useless to them.

Right now in BYOB you may notice that as you're dragging a predicate block toward the hexagonal input slot of a FOREVER IF, etc., the predicate gets a grey border around it for a moment just before it drops into the slot, but once it's in the slot, its appearance is only subtly different from what you're accustomed to: the block fits _into_ the slot rather than resting _on top of_ the control block the way most reporters do. This is a compromise we made to try not to freak out the 8-year-olds. If you drop a predicate into a Predicate-type Input slot in a custom block, you'll see a grey border around it in teh slot. The grey border means the same thing it means when you put a block in a list or in a variable: this block is being used as a value in itself, not being _called_ to produce a value.
