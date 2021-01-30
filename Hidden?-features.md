There are a number of features that Woogles supports that we have not yet exposed to everyone yet. We will, at some point.

## Keyboard shortcuts

We have a number of keyboard shortcuts, especially handy for blitz. They are as follows:

- double-click resign, pass, challenge button (no need to confirm these actions with double-click)
- 22=pass 33=challenge 4=exchange
- when exchanging, press - to toggle the tiles selected. for example, type 4 E - Enter to exchange 6 and keep E.
- $=exchange all tiles
- down=reset rack
- up=shuffle
- left/right=toggle arrow direction
- space=move arrow forward
- backspace=delete and move arrow backward

## Telestrator

You can draw on the Woogles board! For now, this feature is hidden. This is how you enable it.

1) Open your developer console in your web browser. For both Chrome and Firefox, the keyboard shortcut for this is Command + Option + I. You can also find it somewhere in a menu, labeled something like Developer Tools.
2) In the console that pops up, type in the following, and press Return:

```localStorage.setItem('enableScreenDrawing', 'true')```

3) Refresh your Woogles page
4) Now, you can use the telestrator:

- Focus on the board (click on it), then press 0, then:

```
0 = Toggle drawing on/off
U = Undo
W = Wipe
R = Red pen
G = Green pen
B = Blue pen
Y = Yellow pen
E = Eraser
```

So, for example:
Every command begins with a 0. 

If you want to draw a blue line, you would first do 00 to enable drawing mode, then do 0B and then draw with your RIGHT mouse button. You can wipe the drawing with 0W, and you can turn off the drawing by pressing 00 again.

0U undoes your last line, 0E lets you erase with the right mouse button, etc.

You can see an example video of the telestrator here: https://www.twitch.tv/wanderer15/clip/SlipperySmokyPlumberRlyTho?filter=clips&range=30d&sort=time

## ECWL

If you want to play with an English Common Word Lexicon, do steps 1 and 2 above, except your localStorage line looks like:

```localStorage.setItem('enableECWL', 'true')```

You must also have all lexicons enabled (go to your profile and click on the slider at the top to enable all lexicons).

Now you can play a very small dictionary of only common words. This dictionary is subject to change at any time as we experiment with it.