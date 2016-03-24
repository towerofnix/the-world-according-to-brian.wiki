*(By Jens; see: http://scratchforums.blob8108.net/forums/viewtopic.php?pid=377139#p377139)*

You guys are soo awesome! Like Brian said: Keep those bug reports coming, then we'll soon have a more stable version. Let me just point you some non-obvious features that are new to BYOB 3:

**Script and Block Variables**

Whenever you see one of those "elevated" variables in a block that indicates that you can drag a copy of it off to somewhere else (I'm calling those templates). You already knew that one, of course.

Also, you can just click on the template and rename it to something else (like "foo") ![:)](http://scratchforums.blob8108.net/forums/img/smilies/smile.png) This also works for your own externalized variables (look at the "upvars" in Brian's tutorial).

In the Block Editor you can still press the "make a variable" button. This creates a new reporter in the Block Editor's variables pane. Also, if you delete a parameter (a variable template) from the block definition's head line (we're calling this one the prototype) that variable moves to the Block Editor's variable pane. You can also drag variables from teh Block Editor's variables pane and drom them on the prototype to turn them into parameters (but only if a parameter of that name doesn't already exist).

If you want to turn block variables (e.g. from an old BYOB project) into script variables, you can right-click / ctrl-click onto the Block Editor's scripting area and select the option to "turn block variables into script variables".

**Importing Sprites**

You should be able to open any project in BYOB. Currently there's a bug in the project reading code (thanks for the report!) that occasionally leads to projects not loading. I've already fixed that, it'll be in the next release.

You can currently only import sprites that have been exported from BYOB. I'm working hard on a solution that will let you also import sprites exported from Scratch.

**Browsing the BYOB Source Code**

You can look at the underlying BYOB source code (all of it) in the *Elements* window by right clicking on any non-BYOB block. What you see in this window looks like Scratch, but it is really Smalltalk. You can also look at any other class or method in the whole system that way. It's all open for you to look at. The cool thing about it (I think) is that it makes you realize that "serious" programming of complex systems like Scratch or BYOB boils down to nothing more than what you can now do for yourself in BYOB.

Yeah, eventually we'll also post a developer's image for all of you who want to draw your own logo and skin ![:)](http://scratchforums.blob8108.net/forums/img/smilies/smile.png)
