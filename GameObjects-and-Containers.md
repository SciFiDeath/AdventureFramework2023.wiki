### GameObject

A `GameObject` is every object that implements the `IGameObject`-interface. Every SVGElement also implements it.
This interface looks like this:

```cs
public interface IGameObject
{
	public string Id { get; set; }
	public int? ZIndex { get; set; }
	public bool Visible { get; set; }
	public void Kill();

    // Behind the scenes stuff
	public event EventHandler? OnKill;
	public RenderFragment GetRenderFragment();
}
```

-   `Id`: A unique id for every GameObject. If not specified, it is generated automatically
-   `Zindex`: A nullable integer to specify the order in which things are rendered. Objects with a higher ZIndex will be rendered over objects with a lower one. If you don't specify it, the object will be rendered under every object with a ZIndex of 0 or higher. The render order of objects with no ZIndex is determined by the time that they were added (please don't rely on this too much, there is no guarantee that it will work everytime). Objects with a negative ZIndex will be rendered under the ones with none. So the order is like this: `negative;none;positive`
-   `Visible`: If set to `false`, the object won't be rendered. Defaults to `true` if not specified.
-   `Kill()`: If this method is called (at least if the object inherits from `GameObject`), the object is removed from every `GameObjectContainer` it is in
-   `OnKill`: EventHandler for behind the scenes stuff in `GameObjectContainer. Don't use it in any normal scenario, and if you do, consult the Framework Crew first.
-   `GetRenderFragment()`: Only relevant if you directly subclass the abstract `GameObject` class. So if you don't implement a custom `GameObject`, don't use it.

### SVGElements

Every SVGElement implements `IGameObject`, to the properties and methods above are present there. More information about the specific properties of subclasses of SVGElement can be found in the [SVGElement Reference](SVGElement-Reference)

### GameObjectContainer

A `GameObjectContainer<T>` is a container that can contain objects that implement the `IGameObject`-interface (`<T>` stands for the type of the objects the container holds).
You can create your own containers to group together lots of SVGElements for example. If you create a container, you need to specify the type of the objects it will hold. Here for example `Container` would be a `GameObjectContainer` that holds Rectangles:

```
GameObjectContainer<Rectangle> Container;
```

#### Properties

The `GameObjectContainer` works with an underlying dictionary, so the most important properties of the dictionary are also available.
The key in the dictionary are the `Id` of the object.

-   `string[] Keys`: An array of all the keys the container.
-   `T[] Values`: An array with all the objects contained in the container.
-   `int Count`: The amount of objects in the container.

#### Methods

**Indexer**

`GameObjectContainer[string id] = T value`: This is a so called indexer. You can add objects to the container the same way you assign values to an index in a list or array. You can also access values in this way.

-   `void Add(T element)`: Adds an object to the container. If an object with same Id already exists in the container, an exception will be thrown.

-   `bool Remove(string name)`: Removes the element with the specified Id. Returns `true` if the object was found and successfully removed, `false` if no object with the specified Id was found.

-   `T? Get(string name, T? defaultValue = null)`: Gets the element with the specified Id. If the element is not found, `defaultValue` is returned. If `defaultValue` is unspecified, it returns null.

-   `void KillId(string id)`: Calls `Kill()` on the element with the specified Id. Exactly the same as `GameObjectContainer[string id].Kill()`

-   `void Transform(Action<T> action)`: Calls the `action(element)` for every element in the container.<br>
    `Action<T>` stands for a function that takes one parameter of type `T` (the type of the object the container contains) and has no return value. Is most often a lambda expression such as `(element) => {element.X += 5;}`

-   `void KillAll()`: Calls `Kill()` on every element in the container. Exactly the same as `Transform((e) => { e.Kill(); });`
