If you want to receive inputs from mouse and keyboard directly, and not only when some GameObject event handler fires, you can use the MouseService and the KeyboardService for that. Both the Mouse and Keyboard Service are integrated in the MinigameDefBase, so you can access them in your MinigameDefClass. Both services have events you can subscribe to.

## MouseService

### Events

The MouseService provides 2 events: `OnMouseDown` and `OnMouseUp`. MinigameDefBase has two virtual methods named `OnMouseDown` and `OnMouseUp` which you can override to implement your own event handler.

```csharp
public class MyMinigameDef : MinigameDefBase
{
    public override void OnMouseDown(object? sender, ClickEventArgs e)
    {
        // Do something when the mouse is pressed
    }

    public override void OnMouseUp(object? sender, ClickEventArgs e)
    {
        // Do something when the mouse is released
    }
}
```

The `ClickEventArgs` class has the following properties:

```csharp
public class ClickEventArgs : EventArgs
{
	public int Button; // 0 = Left, 1 = Right, 2 = Middle
	public bool Down; // true = button was pressed, false = button was released
	public int X; // X position of the mouse
	public int Y; // Y position of the mouse
}
```

The values for `X` and `Y` are in SVG-viewBox coordinates, so the same grid you use for all minigame elements.

### Methods

The MouseService also has some methods you can call to get information about the mouse state. The methods are:

-   `bool GetButtonState(int button)` - Returns true if the button is currently pressed, false otherwise. The button parameter is an integer, where 0 is the left mouse button, 1 is the right mouse button and 2 is the middle mouse button.
-   `MouseState MouseState` - Returns a `MouseState` object with the current state of the mouse. The `MouseState` class has the following properties:

    -   `int X` - The X position of the mouse
    -   `int Y` - The Y position of the mouse
    -   `bool Left` - True if the left mouse button is pressed, false otherwise
    -   `bool Right` - True if the right mouse button is pressed, false otherwise
    -   `bool Middle` - True if the middle mouse button is pressed, false otherwise

-   `async Task SetDelay(int delay)` - Sets the delay between mouse coordinate updates in milliseconds. This has some performance ramifications, more on that [here](#note-on-coordinate-update-frequency)
-   `async Task<MouseState> GetMouseStateAsync()` - Returns the current mouse state. Will always be up-to-date, even if mouse coordinate updating is disabled.
-   `async Task<(int X, int Y)> ConvertToSvgCoords(double x, double y)` - Converts the given screen coordinates to SVG-viewBox coordinates. If you use a mouse event handler on your minigame element (such as `OnClick`), you get a `MouseEventArgs` object (The event handler will have `EventArgs` as a parameter, so you'll have to cast it). `MouseEventArgs` has a `ClientX` and `ClientY` property, which are the screen coordinates of the mouse. Use this method to convert those to SVG-viewBox. [More on MouseEventArgs](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.web.mouseeventargs?view=aspnetcore-8.0)The method returns a tuple with the X and Y coordinates. [More on Tuples](https://docs.microsoft.com/en-us/dotnet/csharp/tuples)

### Note on coordinate update frequency

By default, the mouse coordinates are only updated when a button is clicked or when you get the mouse state with `GetMouseStateAsync()`. This is because having a `onmousemove` event handler is already quite performance intensive on itself, and having to calculate the mouse's position in SVG-viewBox coordinates every time the mouse moves would be too much to have enabled at all times. If you want to have the mouse coordinates updated, you can set the delay between updates with the `SetDelay` method. The delay is in milliseconds, so if you set it to `100`, the mouse position will get updated at maximum 10 times per second. If you set it to `0`, there is no delay and every time the mouse moves, the position will get updated. Be aware that this can have a performance impact on your minigame, so use it cautiously. If you don't need the mouse position updated all the time, it's best to leave it at the default value. To manually turn off the tracking, set the delay to `-1` (or any negative number).

### Examples

```csharp
// Get the state of a button
bool leftButtonPressed = MouseService.GetButtonState(0);
```

```csharp
// Get the button state our of the MouseState object
MouseState mouseState1 = MouseService.MouseState;
if (mouseState.Left)
{
    // Do something when the left mouse button is pressed
}
```

```csharp
// Get the mouse state asynchronously
// only works in async methods
MouseState mouseState2 = await MouseService.GetMouseStateAsync();
```

```csharp
// Convert screen coordinates to SVG-viewBox coordinates
private void MyMinigameElement_OnClick(EventArgs e)
{
    // cast the EventArgs to MouseEventArgs
    MouseEventArgs mouseEventArgs = (MouseEventArgs)e;
    // unpack the tuple
    (int X, int Y) = await MouseService.ConvertToSvgCoords(mouseEventArgs.ClientX,  mouseEventArgs.ClientY);
}
```

## KeyboardService

The KeyboardService has many similarities to the MouseService. It also has events you can subscribe to, and methods you can call to get information about the state of the keyboard.

### Events

The KeyboardService provides 2 events: `OnKeyDown` and `OnKeyUp`. MinigameDefBase has two virtual methods named `OnKeyDown` and `OnKeyUp` which you can override to implement your own event handler.

```csharp
public class MyMinigameDef : MinigameDefBase
{
    public override void OnKeyDown(object? sender, KeyEventArgs e)
    {
        // Do something when a key is pressed
    }

    public override void OnKeyUp(object? sender, KeyEventArgs e)
    {
        // Do something when a key is released
    }
}
```

The `KeyEventArgs` class has the following properties:

```csharp
public class KeyEventArgs : EventArgs
{
	public string Key // keycode of the key
	public bool Down  // true = key was pressed, false = key was released
}
```

The `Key` string is the code of the concerned key, you can find a full list of key codes [here](https://www.freecodecamp.org/news/javascript-keycode-list-keypress-event-key-codes/) (the event.code column).

### Methods

The KeyboardService also has some methods you can call to get information about the keyboard state. The methods are:

-   `bool GetKeyState(string key)` - Returns true if the key is currently pressed, false otherwise. The key parameter is a string of the keycode of the key you want to check.
-   `Dictionary<string, bool> GetKeyboardState()` - Returns a dictionary with all the keys and their states. The key is the keycode of the key, and the value is a boolean indicating if the key is pressed or not.

### Examples

```csharp
// Get the state of a key
bool spacePressed = KeyboardService.GetKeyState("Space");
```

```csharp
// Get the state of all keys
Dictionary<string, bool> keyboardState = KeyboardService.GetKeyboardState();
if (keyboardState["Space"])
{
    // Do something when the space key is pressed
}
```

## Note

The MouseService and KeyboardService are not available in the constructor of the MinigameDefBase, so you can't use them there. You can use them in the `AfterInit` if you need something to happen at the start of the minigame.
