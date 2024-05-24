In the MinigameDefClass, you also have access to the GameState and the Inventory.

The GameState also contains the Inventory, which is a list of items that the player has collected. The Inventory is a list of strings, and you can add or remove items from the Inventory.

## GameState

The GameState contains a big dictionary of booleans, that can be used to store some data. All of the visibilities of the buttons in the slides are stored in the GameState. That is the main use of the GameState, and you probably won't use it at all in a Minigame. <br> The only thing you might use it for is to store some data that should be accessible globally (also in different minigames). For example, you could check if the player has already done something, so you can unlock the next step in the game. For the implementation of such a thing see [gamestate.json](#gamestate.json).

### Methods

-   `void SetState(string name, bool value)`: Set the value of a GameState entry. If the entry does not exist, it will be created.
-   `bool GetState(string name)`: Get the value of a GameState entry. If the entry does not exist, it will return true.
-   `bool CheckForState(string name)`: Check if a GameState entry exists.
-   `bool TryGetState(string name, out bool value)`: Try to get the value of a GameState entry. If the entry does not exist, it will return false and value will be false.
-   `void ToggleState(string name)`: Toggle the value of a GameState entry. If the entry does not exist, it will raise an error.
-   `TryToggleState(string name)`: Try to toggle the value of a GameState entry. If the entry does not exist, it will return false.
-   `AddItem(string id)`: Add an item to the Inventory.
-   `RemoveItem(string id)`: Remove an item from the Inventory.
-   `bool CheckForItem(string id)`: Check if an item is in the Inventory.

### gamestate.json

While you can add entries to the GameState using `SetState`, I don't recommend this. Instead, you should use the `gamestate.json` file. This file is an object with string keys and boolean values. If you add an entry to this file, it will be loaded into the GameState. Make sure to name the entries in a way that makes sense, it is better to be overdescriptive than to be too short. Beware of the fact, that the visibilities of the slides are named in the format `slideId.buttonId`, so make sure that your keys don't collide with these.
