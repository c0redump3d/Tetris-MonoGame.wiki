# Adding Custom Draw & Update Calls 
To start adding custom draw & update calls to Tetris, you need to find out when it will need updating. For example, is it a game feature? If so, you will want to use ```InGameManager.cs``` (Only rendered & updated when in-game) and if it is for the menu state, then you will want to use ```GameManager.cs``` (Rendered & updated at all times).

Once you have figured this out, it is as simple as opening either of the following classes and adding your custom draw & update calls.

Here is an example of a custom class:
```c#
class CustomClass
{
    private float curTime = 1000f; //(1000ms = 1 second)

    //Create a static reference to our class so we can draw & update it later.
    private static CustomClass _instance;
    public static CustomClass Instance
    {
        get
        {
            return _instance ??= new CustomClass();
        }
    }

    public void Draw(SpriteBatch spriteBatch)
    {
        // This will draw a centered string at the center of the screen.
        spriteBatch.DrawCenteredString(Fonts.Hoog18, "Hello, World!", new Vector2(640, 360), Color.Red);
    }

    public void Update(GameTime gameTime)
    {
        //every update tick, this will subtract from our curTime until it reaches 0.
        curTime -= gameTime.ElapsedGameTime.Milliseconds;

        //once curTime has reached 0
        if(curTime <= 0)
        {
            //Do stuff in here every second.
            curTime = 1000f; // reset the timer.
        }
    }
}
```

Then, decide when you want the game to update/draw this custom class (in-game, or in menus)

In this instance, we are going to update/draw it when the player is in the menu state(not in-game), so we would open ```GameManager.cs``` and do something like the following:

```c#
public void DrawAll(SpriteBatch gameBatch, SpriteBatch screenBatch, GameTime gameTime)
{
    screenBatch.Begin();
    screenBatch.Draw(Globals.GradientBackground, new Vector2(0, 0), Color.White);
    screenBatch.End();
    Gui.Instance.DrawGui(gameBatch, gameTime);
    InGameManager.Instance.DrawGame(gameBatch, screenBatch);
    Gui.Instance.DrawPanels(screenBatch, gameTime);
    //Custom drawing code!
    CustomClass.Instance.Draw(screenBatch);
}

public void UpdateAll(GameTime gameTime)
{
    Globals.GameTime = gameTime;
    OnKeyPress();
    NetworkManager.Instance.UpdateNetwork(gameTime);
    InGameManager.Instance.UpdateGame(gameTime);
    Gui.Instance.Update(gameTime);
    TimerUtil.Instance.UpdateTimers(gameTime);
    //Custom update code!
    CustomClass.Instance.Update(gameTime);
}
```

In this case, the custom class would be the last to update and be drawn. Update/Draw calls are run from top to bottom, meaning all other game functions would be updated before the CustomClass, so if needed, move the custom update/draw calls to where ever needed.

# The difference between GameBatch & ScreenBatch
Notice the first two of the three parameters that are required for the Draw function:
```c# 
public void DrawAll(SpriteBatch gameBatch, SpriteBatch screenBatch, GameTime gameTime)
```

```gameBatch```'s Matrix is translated to the game's board coordinates, meaning position (0,0) would be at the top-left of the in-game Tetris board.

This is different from ```screenBatch```, where there is no matrix conversion, meaning position (0,0) would be the top-left of the window.

If you are attempting to draw to just the Tetris game board, its width and height is 320x656.

*These differences only matter if you're adding custom drawing code to the in-game state.*