The Framework has a debug mode that enables certain features that are useful for debugging and testing. It is enabled by default and should only be changed by the Framework crew. The debug mode is controlled by the `Debug` property in `/Framework/Pages/Index.razor`. **Don't touch under normal circumstances!**

## Debug Mode Features

The Debug mode has two main features:

-   **SlidesVerifier**: This is a tool that checks the correctness of the json files for the slides. It can detect almost every error in the json files, like missing properties, incorecct actions, non-existant routes, etc. With the debug mode enabled, the SlidesVerifier will run every time you open the main page in the browser. If there are any errors, they will be displayed in the console of the browser. The SlidesVerifier is a great tool to check if your slides are correct and will work as intended. Also the error messages are great and it is really helpful to actually read them, as they contain a lot of information about where the error is and what the error is.

-   **Debug Console Commands**: The debug mode also enables certain commands that can be executed via the browser console. Those commands are useful for testing stuff. The following section will exlain the commands in detail.

## Debug Console Commands

The debug methdods can be called in the browser console. All commands have the predix `debug.`. An example functino call would look like this:

```js
debug.route("SomeSlide");
```

The following commands are available:
All commands marked with a `*` are shorthands for an action and are used in the same way as the [actions in the json files](Slides_json_spec#Actions).

-   `action(action: Array<string>) Executes an action. The parameter is an array of strings, where the first element is the action type and the rest are the parameters. Example: `debug.action(["Route", "SomeSlide"])`. Work in the same way as the [actions in the json files](Slides_json_spec#Actions).

-   `actions(actions: Array<Array<string>>)`: Executes multiple actions. The parameter is an array of arrays of strings, where the first element of each array is the action type and the rest are the parameters. Example: `debug.actions([["Route", "SomeSlide"], ["AddItem", "SomeItem"]])`. [actions in the json files](Slides_json_spec#Actions).

-   `*route(id: string)`: Routes to a slide. The parameter is the id of the slide. Example: `debug.route("SomeSlide")`.

-   `*setGameState(id: string, val: string)`: Sets a value in the GameState. The first parameter is the key, the second the value. Example: `debug.setGameState("SomeKey", "true")`.

-   `*addItem(id: string)`: Adds an item to the inventory. The parameter is the id of the item. Example: `debug.addItem("SomeItem")`.

-   `*removeItem(id: string)`: Removes an item from the inventory. The parameter is the id of the item. Example: `debug.removeItem("SomeItem")`.

-   `*playSound(id: string)`: Plays a sound. The parameter is the path of the sound. Example: `debug.playSound("some/sound/file.wav")`.

-   `*playMusic(id: string)`: Plays a music track. The parameter is the path of the music track. Example: `debug.playMusic("some/music/file.wav")`.

-   `*stopMusic()`: Stops the music.

-   `*playVideo(points: string, path: string)`: Plays a video. The first parameter is the shape data. The second the path of the video, Example: `debug.playVideo("100,300,1000,1000", "some/video/file.mp4")`.

-   `getSlideId()`: Console logs the id of the current slide.

-   `getSlideContent()`: Console logs the raw json of the current slide.

-   `getButtons()`: Console logs the buttons of the current slide.

-   `getGameState(id: string)`: Console logs the value of a specific GameState entry.

-   `items()` Console logs the items in the inventory.

-   `redbull(amount: number = 0)`: Logs the current amount of redbulls the player has. If a non-zero amount is given, the redbull amount is changed by that value. Example: `debug.redbull(5)`.

-   `update()`: Is supposed to force a re-render of the slide, to show GameState changes for example. It does not seem to work properly.

-   `reRoute()`: Routes to a random slide and then right back. Used in place for `update()`, as this method actually displays all changes properly.

-   `getSaveString()`: Prints the save-string containing the entire GameState.

-   `loadSaveString(saveString: string)`: Load the game from a given save-string.