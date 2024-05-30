In the MinigameDefClass, you have access to the GameState and the Inventory.

> Note: The GameState is a class with contains all the methods listed here. The GameState also refers to the dictionary of bools that is contained by the GameState _class_. Might be confusing, but we're stuck with it.

## GameState

The GameState contains a big dictionary of booleans, that can be used to store some data. All of the visibilities of the buttons in the slides are stored in the GameState. That is the main use of the GameState, and you probably won't use it at all in a Minigame. <br> The only thing you might use it for is to store some data that should be accessible globally (also in different minigames). For example, you could check if the player has already done something, so you can unlock the next step in the game. For the implementation of such a thing see [gamestate.json](#gamestate.json).

### Methods

-   `void SetState(string name, bool value)`: Set the value of a GameState entry. If the entry does not exist, it will be created.
-   `bool GetState(string name)`: Get the value of a GameState entry. If the entry does not exist, it will return true.
-   `bool CheckForState(string name)`: Check if a GameState entry exists.
-   `bool TryGetState(string name, out bool value)`: Try to get the value of a GameState entry. If the entry does not exist, it will return false and value will be false.
-   `void ToggleState(string name)`: Toggle the value of a GameState entry. If the entry does not exist, it will raise an error.
-   `bool TryToggleState(string name)`: Try to toggle the value of a GameState entry. If the entry does not exist, it will return false.

### gamestate.json

While you can add entries to the GameState using `SetState`, I don't recommend this. Instead, you should use the `gamestate.json` file. This file is an object with string keys and boolean values. If you add an entry to this file, it will be loaded into the GameState. Make sure to name the entries in a way that makes sense, it is better to be overdescriptive than to be too short. Beware of the fact, that the visibilities of the slides are named in the format `slideId.buttonId`, so make sure that your keys don't collide with these.

## Inventory

The GameState also contains the inventory, which is a list of all items that the player currently has. The naming might be confusing, but you should not confuse the GameState _class_ with the dictionary of bools it contains (often referred to as the GameState).

### Methods

-   `void AddItem(string id)`: Add an item to the Inventory.
-   `void RemoveItem(string id)`: Remove an item from the Inventory.
-   `bool CheckForItem(string id)`: Check if an item is in the Inventory.

### items.json

For you to be even able to add items to the inventory, said items first need to exists. You can declare items in the `items.json` file. This file is an object with string keys and object values. The object values then in turn contain the following keys:

-   `name`: The name of the item.
-   `description`: The description of the item.
-   `image`: The path to the image of the item.

The keys of the items in the `items.json` file are the ids you use to add items to the inventory.

## RedBull

RedBulls are apparently some magical potion now. Because they are special, the player can have multiple of them, not only 1 as with all other items. The RedBulls are also stored in the GameState. They are builtin, so you don't need to declare anything anywhere and can just use the following methods:

>Note: This is a property, not a method, so don't add parentheses after it.
- `int RedBullCount`: The amount of RedBulls the player has.
- `void AddRedBull(int amount = 1)`: Add a RedBull to the player's inventory. The default amount is 1.
- `void RemoveRedBull(int amount = 1)`: Remove a RedBull from the player's inventory. The default amount is 1.

If you don't want to specify an amount of RedBulls to add or remove, you can just ignore the parameter and use it like that:
```cs
AddRedBull(); // Adds 1 RedBull
RemoveRedBull(); // Removes 1 RedBull
```

If you want to add or remove multiple RedBulls at once, you can specify the amount like this:
```cs
AddRedBull(5); // Adds 5 RedBulls
RemoveRedBull(5); // Removes 5 RedBulls
```