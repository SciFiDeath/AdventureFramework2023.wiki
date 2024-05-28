# Disclaimer

This class just avoids boilerplate code and introduces a bit of consistency to the dialogue layout. You can use your own shapes and logic to create dialogue using the already existent Text. This class will be updated but usage and behavior should stay the same.

# Class Methods explained

`DrawQuitButton()` returns an Image with the following info:

-   Image path of an arrow pointing to the left
-   X, Y, Z, Width, Height

`DrawForwardButton()` does the same as `DrawQuitButton()` but with a right arrow image

`DrawSpeechBubble(string speaker, string message, bool autoPlacement = true, int x = CENTERX, int y = CENTERY)` takes a name and message and generates a Rectangle Element, Text Element for the message and a Text Element for displaying the speaker name. `autoPlacement` is set to true by default which places the generated Bubbles at fixed places depending on who speaks. Here are the rules for placing:
 - If only one speaker is involved in the dialogue the bubble will be placed in the center.
 - If the speakers name is "Player" then the bubble will be placed at the bottom center unless rule 1 applies
 - If there is no speaker called "Player" then the second Speaker in the dialogue will be placed at the bottom center
 - If there are more than two speakers then the third will placed at the same position as the first speaker. If you have more than two speakers than I would just choose the position yourself by **setting autoPlacement to false and setting x and y**.

Ultimately it returns these Elements in a `GameObjectContainer<SVGElement>`

If you want to change the properties of any element in the Container you can use `Container.Values` to get the elements and then adjust them.

## Minigame Example that uses Dialogue

```cs

namespace Framework.Minigames.MinigameDefClasses;

public class DimitriDialogue : MinigameDefBase
{

    public override string BackgroundImage {get; set;} = "images/HM3_hallwayN.jpg"; // Background Image


	//DIALOGUE STUFF
	private Image QuitButton { get; set;}
	private Image ForwardButton { get; set;}

	private Dialogue dialogue;

	//MINIGAME STUFF
	[Element]
	public required Rectangle NpcHitBox { get; set;}

	List<List<string>> messages = [
		["player", "Hello"],
		["npc", "bring me something"],
		["player", "Hello"],
		["npc", "did you bring it?"],

	];

	public DimitriDialogue(){

		dialogue = new Dialogue(messages);

		NpcHitBox = new(){
			X = 1500,
			Y = 1000,
			Width = 100,
			Height = 100,
			Fill = "green",
			OnClick = async (args) => {Console.WriteLine("Click On NPC"); await StartDialogueAsync();}
		};

	}

	public async Task StartDialogueAsync(){

		bool quit = false;
		bool forward = false;

		//Create forward and quit button
		QuitButton = dialogue.DrawQuitButton();
		ForwardButton = dialogue.DrawForwardButton();

		AddElement(QuitButton);
		AddElement(ForwardButton);

		QuitButton.OnClick = (args) => {quit = true; Console.WriteLine("Quit"); };
		ForwardButton.OnClick = (args) => {forward = true; Console.WriteLine("Forward");};

		Update();


		foreach (List<string> speech in messages){

			GameObjectContainer<SVGElement> Bubble = dialogue.DrawSpeechBubble(speech[0], speech[1]);

			AddElementsInContainer(Bubble);

			Update();

			await WaitForConditionAsync(() => forward || quit);

			foreach (string key in Bubble.Keys){
				Elements.Remove(key);
			}

			if (quit == true){

				Update();
				break;
			}

			forward = false;

			Update();
		}


	}

	private async Task WaitForConditionAsync(Func<bool> condition)
{
    while (!condition())
    {
        await Task.Delay(100); // Check the condition every 100 milliseconds
    }
}



}
```
