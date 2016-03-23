*See: http://scratchforums.blob8108.net/forums/viewtopic.php?pid=376985#p376985*

> **demosthenes wrote:**
>
> Wow! You've really thought of everything ![:D](http://scratchforums.blob8108.net/forums/img/smilies/big_smile.png)
>
> Offstage sprites ![:D](http://scratchforums.blob8108.net/forums/img/smilies/big_smile.png)

Yeah, actually that was write at the beginning of my collaboration with Jens. I had written a program that made big recursive fractals, and if they got bigger than the stage size, the sprite ended up not retracting its steps correctly because it would get stuck in one place when trying to move offstage, and so its idea of its location was wrong. Jens fixed it by letting my sprite offstage, so it is conceptually drawing on an infinite stage of which we see only a finite window. (Not everyone remembers this any more, but that's the reason for the name "window"; the onscreen rectangle is a limited view onto an infinite plane.)
