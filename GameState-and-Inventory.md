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

### Examples

```csharp
GameState.SetState("hasKey", true); // Set the value of the GameState entry "hasKey" to true
GameState.GetState("hasKey"); // Get the value of the GameState entry "hasKey"
GameState.CheckForState("hasKey"); // Check if the GameState entry "hasKey" exists
GameState.ToggleState("hasKey"); // Toggle the value of the GameState entry "hasKey"
```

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

### Examples

```csharp
Inventory.AddItem("key"); // Add the item with the id "key" to the Inventory
Inventory.RemoveItem("key"); // Remove the item with the id "key" from the Inventory
Inventory.CheckForItem("key"); // Check if the item with the id "key" is in the Inventory
```

## RedBull

RedBulls are apparently some magical potion now. Because they are special, the player can have multiple of them, not only 1 as with all other items. The RedBulls are also stored in the GameState. They are builtin, so you don't need to declare anything anywhere and can just use the following methods:

> Note: This is a property, not a method, so don't add parentheses after it.

-   `int RedBullCount`: The amount of RedBulls the player has.
-   `void ChangeRedBull(int amount)`: Add or remove RedBulls. If you want to add RedBulls, use a positive number, if you want to remove RedBulls, use a negative number.

```csharp
var x = GameState.RedBullCount; // Get the amount of RedBulls the player has

GameState.ChangeRedBull(1); // Add 1 RedBull
GameState.ChangeRedBull(-1); // Remove 1 RedBull

GameState.ChangeRedBull(3); // Add 3 RedBulls
GameState.ChangeRedBull(-3); // Remove 3 RedBulls
```
