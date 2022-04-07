# Button Control
The Button control takes the following parameters:
```c#
public Button(Vector2 pos, string text, SpriteFont font, bool showBox = true)
```

Pretty self-explanatory, we need to give the Button a position, through a vector, for example ```new Vector2(640, 360)```, which would draw the button in the center of the screen.

The next two parameters, ```text``` and ```font``` relate to the text that will be drawn inside the Button box. Lets make it say "Hello, world!" with Hoog24 font: ```"Hello, world!", Fonts.Hoog24```

And finally, ```showBox``` is true by default, but if set to false, the box around the button will not be drawn, so it will just show the text.

Here is our finished button, which we will store in a variable called myButton:
```c#
var myButton = new Button(new Vector2(640,360), "Hello, world!", Fonts.Hoog24);
```

Now, a button is obviously meant to be clicked, so let's create a function that will run whenever the button is clicked:
```c#
private void ButtonClicked(object sender)
{
    //Run this code when myButton is clicked!
}
```

Now that we have our custom function, let's tell myButton to run it whenever that button is clicked:
```c#
myButton.OnClick += ButtonClicked;
```

Now ```ButtonClicked``` will be called whenever ```myButton``` has been clicked!

# Image Control
This control will allow you to easily draw images anywhere on the screen. This class is mainly used for drawing images to panels, not menus.

The image control has two separate initializers:
```c#
public Image(Vector2 pos, Texture2D[] parts, string[] colors, float scale = 1f)
```
and
```c#
public Image(Vector2 pos, Texture2D image, Color color, float scale = 1f)
```

For most cases, you will simply want to use the second initializer, as you only provide a single Texture2D.

```c#
//Draw my image at 100,100 at half its normal size.
new Image(new Vector2(100,100), myCustomTexture, Color.White, 0.5f);
```

But, if you need to draw something that is made up of multiple parts, like the in-game GUI for example, you can use the first initializer.

The reason why the color array is a string is that it uses ```ColorManager.cs```, which manages all UI colors to allow them to be changed by the user (ColorCustomizer). The provided string will be used as a key to which a ```Color``` value should be returned. Read more on the Color Manager page.

An example use of the first initializer type:
```c#
//Draw the in-game GUI to a single image and scale it to half its size.
new Image(new Vector2(0,0), new []
{
    Globals.GuiSPLayers[0], // Texture2D
    Globals.GuiSPLayers[1],
    Globals.GuiSPLayers[2],
    Globals.GuiSPLayers[3],
    Globals.GuiSPLayers[4],
    Globals.GuiSPLayers[5]
}, new []
{
    "Game Box Grid", // ColorManager key
    "Game Box Background",
    "Game Box Border",
    "Score Border",
    "Score Background",
    "Score Text",
}, 0.5f);
```

This creates an image made up of all of the provided textures along with using the provided ColorManager color.

# Panel Control
Panels are basic draggable and hideable windows that hold their own set of UiControls.

Panels have the following initializer:
```c#
public Panel(string categoryName, int x, int y, bool persistent = false, int maxRow = 5)
```

This alone is pretty easy to understand. You will want to give the panel a name, which is what the ```categoryName``` parameter is for. This value is drawn on essentially what is the 'title' bar of the panel. Then, give it a position.

The two last parameters are where things get a bit interesting. The ```persistent``` parameter is false by default, but when true, the panel will remain on-screen, even when the menu changes (UiControls are typically reset when changing screens). This may be useful in certain cases, for example, all debug panels are created with the persistent parameter set to true. 

Then, the ```maxRow``` parameter controls how many UiControls are allowed to be in each row. By default this value is five, meaning when we reach 5 UiControls, the panel will automatically create a new row to the right of the previous row and repeat this process over and over.

An example of creating a panel:
```c#
//Creates a non-persistent panel that allows a maximum of three controls per row.
var myPanel = new Panel("My Panel", 100, 100, false, 3);
```

Then, to add controls to the panel it is as simple as doing something along these lines:
```c#
//Adds a button to the panel's window!
myPanel.AddControl(myPanelButton = new Button(new Vector2(640,360), "Hello, world!", Fonts.Hoog24));
```

Unfortunately, as of Tetris v2.0 there is currently no ```GetControlFromType``` function, so the only way to access your created controls for the panel would be by assigning a variable to the said control.

*Note that this is planned to be implemented in a later version.*

```c#
//Change the panel button's text.
myPanelButton.Text = "Click me!";
//Tell the panel button to run DoStuff(o) when clicked.
myPanelButton.OnClick += DoStuff;
```

One more thing to note about how controls are managed in panels is that all positions for created controls are completely ignored. This means the created vector for ```myPanelButton``` is ignored and is simply drawn where ever the panel needs to put it (based on the auto-layout of the panel). They're laid out in the order they were created.

Other than that, adding more controls is exactly the same as adding a control to a GuiScreen.

# Paragraph Control
Used for drawing centered & long paragraphs (duh)!

Paragraphs have the following initializers:
```c#
public Paragraph(string text, SpriteFont font, Vector2 position, float spacing = 300)
```
and 
```c#
public Paragraph(string text[], SpriteFont font, Vector2 position, float spacing = 300)
```

The difference between these two initializers should be pretty self-explanatory. For the first initializer, you pass in a single string containing all of the text you want to draw, which can be handy. But, the second initializer is used for setting specific breaks, even if the ```spacing``` parameter has not been reached.

The ```spacing``` parameter sets how long(width) the string is allowed to be, and if it surpasses that number, it will break the string into a newline.

Here are two examples of using the paragraph control:
```c#
//If the string surpasses a width of 100, which it will, in this case, break up the string.
new Paragraph("This is a super long string that might need to be broken up into multiple lines because it contains so many words!", Fonts.Hoog18, new Vector2(50,50), 100f);
```
and
```c#
string[] myText = new [] {
"My first line.",
"My second line.",
"My third line."
};

//Draws each index as its own separate line.
new Paragraph(myText, Fonts.Hoog18, new Vector2(50,50));
```

For this second example, strings will still be broken up if it exceeds the spacing parameter, so don't worry about that!

# Slider Control
Sliders have the following initializer:
```c#
public Slider(float value, string name, float x, float y, int width = 200, int height = 30)
```

The ```value``` parameter will need to be a value between ```0f``` and ```1f```. Which will then be multiplied by the ```Multiplier``` property when *drawn* (NOT when retrieving its value!).

For example, when creating a slider for managing color, you might want to set the ```Multiplier``` property to ```255```, which would then multiply its current value by ```255```.

So, if the value was ```0.2f```, accessing the sliders ```GetValue()``` function will still return a value of ```0.2f```, but the values text drawn within the slider will be multiplied by ```255``` (so, in this case, it would read ```51```).

Sliders also have two custom events, ```Dragging```, which is called when the user is dragging the slider, which can be useful for updating whatever you need only when the user is dragging the slider, and ```ReleaseMouse``` event, which is called when the user stops holding the left click button or otherwise stops dragging the slider.

# TextBox Control
Textboxes have the following initializer:
```c#
public TextBox(int x, int y, string defaultText, int maxLength, string textFilter = "", int width = 500, int height = 50)
```

Really, there are only two key interests within this initializer, that being the ```maxLength``` and ```textFilter``` parameters. The ```maxLength``` parameter specifies how many characters are allowed to be typed within the textbox, and ```textFilter``` allows you to specify a set of characters that are allowed to be typed into the textbox. The default value is ```^[a-zA-Z0-9.\-]*?$```, which allows all characters. If you want a textbox that only allowed numbers, you would set ```textFilter``` to ```^[0-9]*$```.