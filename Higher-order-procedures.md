*See: https://scratcharchive.asun.co/forums/viewtopic.php?pid=372936#p372936*

Okay, some more on higher order procedures:

![acronym](http://www.cs.berkeley.edu/~bh/acronym.gif)

So, to make an acronym from a phrase, first we turn the string of characters into a list of words.  Then we eliminate the unimportant words that shouldn't be part of the acronym.  Then we make a list of the first letters of the remaining words.  And finally we string the items of that list together into a single word.

Now, this wouldn't be too amazing if MAP and KEEP and COMBINE were built-in blocks of BYOB.  But they're not; they're custom blocks that I wrote.  So, when writing the MAP block, for example, I want to call the LETTER 1 OF block repeatedly, once for each word in the list.  How do I do that?  I use CALL, which is the reporter equivalent of RUN.  And that first input to MAP isn't the first letter of some particular word.  It's not a letter at all; it's a reporter, the LETTER 1 OF block itself, taken as a datum.  MAP can be used with *any* reporter, including one you write yourself.
