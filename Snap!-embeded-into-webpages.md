*See: https://scratch.mit.edu/discuss/post/3045869/*

> **simple_schoolteacher wrote:**
>
> Snap! written in Javascript, so the programs made on it can be embedded in web pages without the Snap IDE? How can I do this with my students?

Well, technically, the IDE is still there, but you can make it either invisible on startup or absolutely inaccessible.

There are several ways to include a pointer to a project in the URL when starting Snap<i>!</i> in order to load a project automatically. You can think of such a URL as just running the project rather than as running Snap<i>!</i>, especially if the URL says to start in presentation mode and click the green flag. The general form is

```
http://snap.berkeley.edu/run#verb:project&flag&flag…
```

The "verb" above can be any of **open**, **run**, **cloud**, or **present**. The last two are for shared projects in the Snap<i>!</i> cloud; the first two are for projects that have been exported and made available anywhere on the Internet.

Here's an example that loads a project stored at the Snap<i>!</i> web site (not the Snap<i>!</i> cloud!):

```
http://snap.berkeley.edu/run#open:http://snap.berkeley.edu/snapsource/Examples/vee.xml
```

The project file will be opened, and Snap<i>!</i> will start in edit mode (with the program visible). Using **#run:** instead of **#open:** will start in presentation mode (with only the stage visible) and will "start" the project by clicking the green flag. ("Start" is in quotation marks because there is no guarantee that the project includes any scripts triggered by the green flag. Some projects are started by typing on the keyboard or by clicking a sprite.)

If the verb is **run**, then you can also use any subset of the following four flags:

<table>
<tr><td>&editMode <td>Start in edit mode, not presentation mode.
<tr><td>&noRun <td>Don't click the green flag.
<tr><td>&hideControls <td>Don't show the row of buttons above the stage (edit mode, green flag, pause, stop).
<tr><td>&noExitWarning <td>When closing the window or loading a different URL, don’t show the browser "are you sure you want to leave this page" message.
</table>

The last of these flags is intended for use on a web page in which a Snap<i>!</i> window is embedded.

Here's an example that loads a shared (public) project from the Snap! cloud:

```
http://snap.berkeley.edu/run#present:Username=jens&ProjectName=tree%20animation
```

(Note that "Username" and "projectName" are TitleCased, even though the flags such as "noRun" are camelCased. Note also that a space in the project name must be represented in Unicode as **%20**.) The verb **present** behaves like **run**: it ordinarily starts the project in presentation mode, but its behavior can be modified with the same four flags as for **run**. The verb **cloud** (yes, we know it’s not a verb in its ordinary use) behaves like **open** except that it loads from the Snap<i>!</i> cloud (with Username and ProjectName instead of a URL) rather than from the Internet in general.

P.S. Having said all that, we really recommend letting students see the code of a project – that's how they learn.