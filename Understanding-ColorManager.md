# Understanding ColorManager
If you open ```ColorManager.cs``` you will see that there is only a initializer, which creates a dictionary and stores many keys and colors.

An example:
```c#
GuiColor.Add("Button Background", new Color(63, 64, 65));
```

# Adding a Custom Color
To add your own color that is saved & loaded automatically, simply add it to the ```ColorManager.cs``` initializer.

```c#
private ColorManager()
{
    GuiColor = new Dictionary<string, Color>();
    GuiColor.Add("Button Border", new Color(97, 21, 179));
    GuiColor.Add("Slider Background", new Color(63, 64, 65));
    GuiColor.Add("Slider Border", new Color(97, 21, 179));
    GuiColor.Add("Text Box Background", new Color(63, 64, 65));
    GuiColor.Add("Text Box Border", new Color(97, 21, 179));
    GuiColor.Add("Panel Background", new Color(63, 64, 65));
    GuiColor.Add("Panel Border", new Color(97, 21, 179));
    GuiColor.Add("Game Box Background", new Color(63, 64, 65));
    GuiColor.Add("Game Box Border", new Color(97, 21, 179));
    GuiColor.Add("Game Box Grid", new Color(63, 64, 65));
    GuiColor.Add("Gradient Color 1", Color.Purple);
    GuiColor.Add("Gradient Color 2", Color.Black);
    GuiColor.Add("Score Background", new Color(63, 64, 65));
    GuiColor.Add("Score Border", new Color(97, 21, 179));
    GuiColor.Add("Score Text", new Color(97, 21, 179));
    //Add a custom color
    GuiColor.Add("My Color", new Color(255, 100, 60));
}
```

This will allow you to simply call ```ColorManager.Instance.GuiColor["My Color"]``` to get or set the current color of that key.