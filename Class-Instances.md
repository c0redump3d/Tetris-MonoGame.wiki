To begin using the Tetris codebase it is important to understand how to access many of the created classes within the codebase which just so happens to be very easy!

All classes that need to be accessed outside its own, create a publicly accessible static reference to itself at startup.

An example of a class implementing this use (GameManager.cs):
```c#
private static GameManager _instance;
public static GameManager Instance
{
    get
    {
        // if our private instance is null, we create an instance of GameManager
        return _instance ??= new GameManager();
    }
}
```

```GameManager.Instance``` will return the current instance of GameManager, and this can be used for many of the classes within Tetris.

*If you are confused about what GameManager is, please read the Adding Custom Draw & Update Calls page.*