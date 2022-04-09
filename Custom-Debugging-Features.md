Tetris has its own debugging features, including it's own console that you are able to output messages to on-demand.

If you are implementing new features and need to print a console message you can do the following:
```c#
//This will print this message to the debug console, along with the function that called.
Gui.Instance.AddDebugMessage("Hello, world!");
```

The debug console is accessed through `Gui.cs`, as it's instance is created when the Debug Console panel is created.

Speaking of the Debug Console panel, to access this, you can begin by opening the Tetris Debug menu. To access the debug menu, you can press `F4` to open it. To navigate throughout the menu, use the arrow keys & to enable/disable a feature simply press enter.

Tetrimino Names & Info are displayed in-game and will display the positions of each block as well as other player-related statistics

Draw Rotation Tetriminos is helpful if making changes to the Rotation Checker, where it will show the checked possible rotation positions.

Finally, button debug is currently in a half-baked state, as a control list panel is created that will list all created controls on the current menu.