# Game Resolution vs Window Resolution
Tetris runs at a native resolution of 1280x720, meaning that when the window is resized, the RenderTarget is essentially being up-scaled to fit the window size.

This means that all UI needs to be drawn within the 1280x720 border, or else it will simply be off-screen. This is important to note as the window size has no correlation to the actual drawing positions on-screen.

So, when drawing, make sure to only use 0-1280 for x-coordinates and 0-720 for y-coordinates.

If you absolutley need to access the current *window* resolution, you can get the width & height by accessing the ScreenWidth & ScreenHeight properties from ```Globals.cs```:
```c#
var WindowWidth = Globals.ScreenWidth; // returns the window's current width.
var WindowHeight = Globals.ScreenHeight; // returns the window's current height.
```

# Framerate
Tetris attempts to maintain a framerate of 60fps (16.67ms).

__*Uncapping/Changing the framerate will absolutley cause many issues, as physics and game time are tied to the framerate!*__
