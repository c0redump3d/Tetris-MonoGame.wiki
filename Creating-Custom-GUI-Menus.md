# Creating Custom GUI Menus
Tetris offers a simple way of implementing custom UI menus using the ```GuiScreen.cs``` class.

To start creating a custom menu, start by implementing GuiScreen in the custom menu's class.

```c#
class CustomMenu : GuiScreen
```

Once this has been implemented, you can begin implementing your custom menu's features. An example of a custom menu is provided below:

```c#
class CustomMenu : GuiScreen
{
    //Keep track of our clicks
    private int clicks = 0;
    //Access our clickable button
    private Button clickButton;

    //This is called when the menu is initialized!
    public override void SetUp()
    {
        //Important to call the base function first!
        base.SetUp();
        //Add your initializer code here!
        clicks = 0;
        //Create a custom button!
        AddControl(clickButton = new Button(new Vector2(640, 360), "Click Me!", Fonts.Hoog18));
        //Get the newly created button and add a custom event when the user clicks it.
        clickButton.OnClick += sender => clicks++;
        //Let GuiScreen know that we want to manually update/draw our buttons.
        ButtonsDrawn = true;
    }

    public override void Update(GameTime gameTime)
    {
        //No need to update our control here, GuiScreen will take care of that.
        //Update the rest of the screen.
        base.Update(gameTime);
    }

    public override void Draw(SpriteBatch spriteBatch, GameTime gameTime)
    {
        //We call base.Draw first since we want to render our button over everything else.
        base.Draw(spriteBatch, gameTime);
        //Draw our custom control!
        clickButton.Draw(spriteBatch);
    }
}
```

And now we have a functioning custom menu! GuiScreen allows you to override the three shown functions (```SetUp```, ```Update```, and ```Draw```).

But, notice that in ```SetUp``` we call ```base.SetUp()``` first as it will reset all control & image lists! If you set up your controls and then call the base function, all of your newly created controls will be reset.

*Please note, if you are confused about the custom controls, it will be explained in the next section!*

# Adding Controls
To add controls to your menu simply call ```AddControl```. Here is an example (seen above as well):
```c#
AddControl(clickButton = new Button(new Vector2(640, 360), "Click Me!", Fonts.Hoog18));
```

Added controls will automatically be updated, but will need to manually be drawn (Unless the control is a button and the ```ButtonsDrawn``` property is set to false).

# Custom Properties
```GuiScreen.cs``` includes a few properties that can be set when creating a custom menu. These properties include:
- Rain
- ButtonsDrawn
- Opacity

## Rain Property
- This property is set to true by default, and when this property is true, the custom 'Tetris Rain' will be drawn in the background.

- This can be disabled if working on a menu related to gameplay, as it can be quite distracting when playing (Which is why it is disabled in ```GuiInGame.cs```, for example).

## ButtonsDrawn Property
- This property is set to false by default, but when set to true, you will be required to manually add the draw calls for all of your Buttons into your screen's draw function.

- This can be useful if your button is drawing underneath other controls/items on-screen.

- *This functionality will most likely be removed later as all other UiControls require being manually drawn/updated within the screens class anyway.*

## Opacity
- Most of the time you would not want to change this property at all, but if for some reason you need to, you can.

- Changing the opacity to anything below 1f, the screens update function will immediately start increasing its value until it does.

- This property is used for transitions between screens, so for example, when drawing text you would want to multiply the color of the text by the screen's opacity value.
    ```c#
    spriteBatch.DrawString(Fonts.Hoog12, "Hello, world!", new Vector2(0,0), Color.Green * Opacity);
    ```

- So now, if correctly set up, all menu items should fade in and out when opening/closing the menu.

- *I understand this is not the best implementation currently, but will eventually be refactored.*

# Setting the Current Screen

Once we have a functioning menu, we can tell the game to set it to the current menu by calling the ```SetCurrentScreen``` function from ```Gui.cs```:
```c#
Gui.Instance.SetCurrentScreen(new CustomMenu());
```
There is no need to add your draw or update calls anywhere, as this will be managed automatically.

And that's it! Creating & managing menus is super easy! Now we need to learn how to create & manage UiControls.

# Adding UiControls to your menu
Here is a list of the included UiControls in Tetris:
- Button
- Image (in the development branch, currently)
- Panel
- Paragraph
- Slider
- TextBox

As shown in the GuiScreen example above you can start adding controls by using the ```AddConrol``` function.

If you did not want to create a variable for each of the added controls in your menu, another way to access any control is by using the ```GetControlFromType``` function.

```GetControlFromType``` takes two parameters:
  * First, you will need to give the type of control you are trying to find, for example, we might want to find a Button control so, the first parameter would be ```typeof(Button)```. 
  * Then, we need to pass an index to the function. The index is based on how many controls are created of the passed-in type. 

For example, if we wanted the 2nd button control created in the menu, and had 4 buttons and 2 sliders created in the menu, we could call ```GetControlFromType(typeof(Button), 1)```, which would then loop through all Button's, until it found the second index(0 based-index) of the Buttons on-screen.

We can then access it just like any other UiControl:
```c#
//We need to cast Button to the function since we are accessing a property only found in the Button UiControl.
((Button)GetControlFromType(typeof(Button), 1)).OnClick += DoStuff;
```

*For more information about UiControls, please read the page dedicated to them.*