*See: http://scratchforums.blob8108.net/forums/viewtopic.php?id=34284&p=153#p952305*

## Today's vocabulary word

In the script

![cont001](http://byob.berkeley.edu/cont001.png)

we say the ***continuation*** of the block

![cont002](http://byob.berkeley.edu/cont002.png)

is the script

![cont003](http://byob.berkeley.edu/cont003.png)

The continuation means "what is left to do once we compute this result?" Similarly, the continuation of the block

![cont004](http://byob.berkeley.edu/cont004.png)

is the script

![cont005](http://byob.berkeley.edu/cont005.png)

Note that the continuation of a reporter block is a script with one input, whereas the continuation of a command block is a script with no inputs.

## Today's new Snap! feature

CALL / RUN ___ WITH CURRENT CONTINUATION calls or runs its input (which must be a script with one input) with the CALL / RUN...CONTINUATION block's continuation as its input value. Here's how you'd use it (if only we had lists):

![mult](http://byob.berkeley.edu/mult.gif)
