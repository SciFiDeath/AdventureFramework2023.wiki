This is a simple overview of the folder structure of the repository. Not everything is listed, only the folders that are supposed to be used by non-framework crew members. This figure shows the `Framework` folder, not the root-directory of the repo.

> Note: Everything without a file extension is a folder. Things in between `<` and `>` are comments for clarification.

```
Pages
    <you can use this page to test your minigame>
    TestPage.razor
Minigames
    <this is where your .cs files of the minigames go>
wwwroot
    images
        <only for the routing team>
        <example:>
        hm305
            blackboard
                <background image>
                bg.png
                <button images>
                exit_door.png
            blackboard_closeup
                <background image>
                bg.png
            blackboard_closeup.minigame
                <images and stuff, name like you want I guess>

        <and so on>

    minigame_assets
        <put all images/audio-files/videos etc. of you minigame here>
        <make a folder for each minigame, like this:>

        example_minigame
            <images>
            <audio>
            <videos>
            <etc.>

        <and so on>


    slides
        <for routing team>
        <put the .json files for the slides here>

    <for gamestate stuff>
    gamestate.json
    <item declarations>
    items.json
```

### Links to explanations

-   [TestPage.razor](Minigame-Integration#testpage)
-   [gamestate.json](GameState-and-Inventory#gamestatejson)
-   [items.json](GameState-and-Inventory#itemsjson)
