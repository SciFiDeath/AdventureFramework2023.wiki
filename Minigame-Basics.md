## Minimal Minigame

```cs
namespace Framework.Minigames.MinigameDefClasses;

public class MyMinigame : MinigameDefBase
{
    public override string BackgroundImage { get; set; } = "path/to/image.png";
}
```

This is the minimum a Minigame has to implement without the compiler complaining. But this is pretty boring, as it just shows the specified background image and there is no functionality whatsoever

## Add UI-Elements

Every UI ELement (at least as of now) is a SVG-Element. Let's say we want to add a rectangle.
There are multiple ways to do that, each with slight differences.

### Member with direct initialization

One way to add an element is to use the `[Element]` attribute
To add it, just add the attribute to a member of the class which is an SVGElement. You can then initialize it right at the declaration.

```cs
[Element]
public Rectangle Rect { get; set; } = new()
{
    X = 100,
    Y = 100,
    Width = 100,
    Height = 100,
    Fill = "red"
}
```

### Member with initialization in constructor

Initialization at declaration works in most cases, but has the downside of it not being possible to reference non-static members of the minigame-class. You can overcome this issue by defining the element in the constructor of the MinigameDefClass. This is important for most cases where you want to add functions to elements.

```cs
public MyMinigame()
{
    Rect = new()
    {
        X = 100,
        Y = 100,
        Width = 100,
        Height = 100,
        Fill = "red",
    };
}
```

### Dynamic Creation

If you want to create lots of elements at once, or want to create elements in numbers which aren't constant during runtime, you can also add them dynamically. To do that, you just have to add them to the rendering container using `AddElement(GameObject element)`.

> Note: `AddElement` just calls `Elements.Add` internally, but more on that later

```cs
for (int i = 100; i < 1900; i += 100)
{
    var rect = new Rectangle()
	{
	    X = i,
		Y = 100,
		Width = 50,
		Height = 50,
		Fill = "blue",
	};
    AddElement(rect);
}
```

## Event Handlers

Just some shapes on an image aren't really interesting. To make the minigame actually resemble something like a game, we can add Event Handlers

All SVGElements have the Event Handler `OnClick`. To attach a function as said Event Handler, simply set it during object initialization:

```cs
Rectangle Rect = new()
{
    X = 100,
    Y = 100,
    Width = 100,
    Height = 100,
    Fill = "red",
    OnClick = MyFunction
}
```

It is important to note, that non-static functions (functions that access instance data) can't be attached at [initialization at declaration](#member-with-direct-initialization). You have to attach them in the constructor or some other method.

An Event Handler can be any function that follows the schema of `Action<EventArgs>`

For example:

```cs
public static void SayHello(EventArgs args)
{
    Console.WriteLine("Hello World!");
}
```

The function must accept exactly one parameter, which must be of type `EventArgs`.

The following function, if used as an Event Handler, would cause an error:

```cs
public static void SayHello()
{
    Console.WriteLine("Hello World!");
}
```

You can also use lambdas as Event Handlers, as long as they take the required parameter:

```cs
Rectangle Rect = new()
{
    X = 100,
    Y = 100,
    Width = 100,
    Height = 100,
    Fill = "red",
    OnClick = (args) => { Console.WriteLine("Hello World!"); }
}
```

## Update the UI

Let's say you have this rectangle, with an OnClick Event Handler that increases the x-coordinate (moves it to the right):

```cs
Rectangle Rect = new()
{
    X = 100,
    Y = 100,
    Width = 100,
    Height = 100,
    Fill = "red",
    OnClick = Move
};
```

```cs
public void Move(EventArgs args)
{
    Rect.X += 10;
}
```

You will notice that, if you click on the rectangle, the function gets called, but the rectangle stays where it is. This is because Blazor only rerenders the page if it detects some change, and normally, this doesn't happen when you update the properties of an SVGElement.
If you want to force a re-render, you can call the `Update` method, which your minigame class should have inherited from `MinigameDefBase`.

If we modify the `Move` function like this

```cs
public void Move(EventArgs args)
{
    Rect.X += 10;
    Update();
}
```

the rectangle moves when clicked.

## Finish the Minigame

At some point you want your minigame to end. To do this, your minigame-class has inherited another function from `MinigameDefBase`, the `Finish` method.

```cs
void Finish(List<List<string>>? actions, string? route = null)
```

-   `actions`: A list of lists of strings, which work the same way as the Actions in Slides.json TODO:Add Link
-   `route`: A shorthand to route to the Slide specified by the parameter. Defaults to `null`

If you want to finish the minigame and go to a slide with id `"OtherSlide"`, you can call `Finish` like this:

```cs
Finish(null, "OtherSlide");
```

Here the first parameter is set to `null`, as we don't want to pass anything

The aforementioned expression is equivalent to

```cs
Finish([["Route", "OtherSlide"]]);
```

### Backbutton and Default Route

Every MinigameDefClass has a property `BackButton` and a property `DefaultRoute`. The `BackButton` is an `Image` that is displayed in the top left corner of the screen. If you click on it, the minigame will finish with the `DefaultRoute` as the route to go to. To actually use this, you have to override the `DefaultRoute` property. **You need to set this property if the button is visible, otherwise the minigame will throw an error.**

```cs
public override string DefaultRoute { get; set; } = "OtherSlide";
```

The `BackButton` is invisible by default, so if you need it, you can show it by setting the `Visible` property to `true`.

```cs
// in the constructor
public MyMinigame()
{
    BackButton.Visible = true;
}
```

As the `BackButton` is an `Image`, you can also change it's position and size, but that is not recommended, as it would break continuity with the rest of the slides. Only do this if the button, for example, overlaps with some other UI-Element in your minigame.
