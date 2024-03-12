### Add Minigame to Game

There are two ways to add a minigame to the game itself:

#### TestPage

If you want to quickly test your minigame, adding it to the test-page is the best option.

`Framework/Pages/TestPage.razor`:

```
@page "/testpage"

@using Framework.Minigames

<Minigame MinigameDefClass="<full name of the Minigame class>" />
```

The parameter `MinigameDefClass` needs to be set the name of you minigame class, including namespace. E.g. `Framework.Minigames.MinigameDefClasses.MyMinigame`.

**Please note, that if you reload the browser while still being on the test-page (indicated by the `/testpage` at the end of the URL of the tab), the code will be restarted, but the MouseService, KeyboardService, GameState and SlideService will not be initialized. So if you need them, you first have to navigate back to the Index and then go to the test-page.**

#### Slides.json

if you want to properly integrate you minigame into the game, you have to add it in the `Slides.json` file, located at `Framework/wwwroot/Slides.json`. An entry for a minigame looks like this:

**CAUTION: THIS IS CURRENTLY BEING WORKED ON AND WILL BE SUBJECT SUBSTANTIAL CHANGES IN THE NEAR FUTURE**

```json
{
    "MinigameId": {
        "Type": "Minigame",
        "MinigameDefClassName": "full name of minigame",
        "FallbackSlide": "id of slide to route back to"
    }
}
```

-   `MinigameId`: Behaves like `SlideId`, thus must be unique among all Minigames (and slides). Doesn't have to be the name of the minigame-class.
-   `Type`: Must be set to `"Minigame"`, just for the framework to know that it is a minigame
-   `MinigameDefClassName`: Full name of minigame class (including namespace). E.g. `Framework.Minigames.MinigameDefClasses.MyMinigame`
-   `FallbackSlide`: Id of the slide to route back to once `Finish` has been called in the minigame
