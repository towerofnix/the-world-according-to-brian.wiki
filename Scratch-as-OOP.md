*See: https://scratcharchive.asun.co/forums/viewtopic.php?pid=389336#p389336*

> **soupoftomato wrote:**
>
> Doesn't Scratch already use OOP?
>
> I mean, it has sprites which are different objects, and it's oriented around programming them. Sorry if I am sounding stupid, but I am confused.

No, not stupid at all.

You're quite right, Scratch's sprites are objects.  But they're only semi-objects.

Object oriented programming rests on three legs.  (There's a slide about this in the movie; the ideas are part of the [SICP](https://mitpress.mit.edu/sicp/sicp.html) course I teach.)  They are message passing, local state, and inheritance.

Sprites sort of have message passing; they get 1/2 credit for this one.  You can send a message with BROADCAST, but you can't direct it to a single sprite, and you can't include program-generated arguments with the message. (Edit: And BROADCAST-receiving scripts can't report values to the sender.)

Sprites do have persistent local variables; full marks (sorry, comes from hanging out with all those UK Panther people) for that one.

And they don't have inheritance at all.  There's no way to say "I want a sprite just like that one, except for these things" and have changes to the parent reflected in the child.  And no way even to say "I want a sprite just like that one" within a program!

Part of the long-term BYOB plan for taking over the world is to bring sprites up to full OOP status.  We've already solved the message-passing problem; you can use the Sensing-palette [<var> OF <sprite>] block to get access to another sprite's methods; you can call them with arguments, you can get return values from them, you can launch one in a separate thread.  We haven't made sprite inheritance a priority because so many other people are already thinking about that, including the Scratch Team and the Panther gang.  (Maybe we'll just steal their code without attribution --- JUST KIDDING!)

So, why have this other OOP mechanism?  Three reasons I can think of offhand (although based on past performance I'll either forget one or think of another one by the time I get to the end of the list).

1.  Sprites are kind of heavyweight.  They have costumes and collision detection and all kinds of time-and-space-consuming bells and whistles.  If all you want is a counter, you shouldn't need all that other stuff cluttering up your project.

2.  Dispatch-procedure OOP comes free if you have a lexically scoped language and you add lambda.  A visually programmed language in which you physically drag a variable from its point of definition to where you want to use it can't help but be lexically scoped!  [Actually this is a lie; OOP didn't work for a while in pre-alpha BYOB3 versions, because someone, either the Scratch Team or Jens, I'm not sure, thought it was okay to allocate frames on a stack like Those Other Languages.  But since I knew it should have been true, I made Jens fix it. ![:)](http://i.imgur.com/XTMKd1n.png) ]  Of course the tutorial I'm going to have to write about this eventually isn't free. ![:(](http://i.imgur.com/itzqqIX.png)

3.  As a teacher, I think it's valuable for people learning about OOP to be able to look under the hood --- to see that OOP isn't some magic property you sprinkle on a language, but a fairly simple thing anyone can implement.  Sprites are opaque (no puns about the ghost effect please) but dispatch procedure OOP is transparent.

4.  (Edit) nXIII and fullmoon are finding it useful!
