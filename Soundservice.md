# Implementing SFX (sound effects) and background tracks

This service has to be used if you want to change the music in the game, or if you want to play a sfx effect.
### Disclaimer:
The soundservice is **not** set up for each page individually, but is being initialised in the home page. So when you want to test your sound-implementation, don't just reload `https://localhost:7193/testpage`, go back to `https:/localhost:7193` and reload, click on the link for the testpage.


## Methods of the sound service

- `Task PlaySound(string path)` - Plays a sound effect once
- `Task PlayMusic(string path)` - Plays a background track in a loop
- `Task StopMusic()` - Stops the currently playing background track

All those methods are async, so you can use `await` on them. This does not wait until the sound has finished playing. It could be (not tested) that there is a slight delay if you don't use await. (They are just async because of how Blazor works)

<!-- To use these methods, I reccommend to make own methods in your minigame class.  -->
Now you can add this function to the `OnClick` property of an Element, I make an example for every method.
As for the audio file, I reccomend to use `.wav` files. 




### PlayAudio()
As expected, you can use this method to play SFX sounds, it supports only one at the time tho.
<!-- ```csharp
public async Task PlayAudio(string path)
	{
		await SoundService.PlaySound(path); 
	}
``` -->
```csharp
Sfx = new()
	{ // Button for playing sound effect 
	X = 0,
	Y = 400,
	Width = 100,
	Height = 100,
	Fill = "yellow",
	OnClick = (args) => SoundService.PlaySound("/audio/ding.wav") // When clicked, a 'ding' sound is played
};
```
>Alternative with await: `OnClick = async (args) => await PlaySound("/audio/ding.wav")`

### PlayMusic()
Works the same as the `PlayAudio`-Method, but the audiofile of the music is looping. That means that you should only add files that guarantee a smooth loop. If another music track is currently playing and you call this method, it replaces the one that is playing and starts from the beginning.
<!-- ```csharp
public async Task PlayMusic(string path)
	{
		await SoundService.PlayMusic(path); 
	}
``` -->

```csharp
Track = new()
{ // Button for playing second track
	X = 0,
	Y = 200,
	Width = 100,
	Height = 100,
	Fill = "blue",
	OnClick = (args) => SoundService.PlayMusic("/audio/doom-soundtrack.wav") // When clicked, the Backgroundtrack is played 
};
```
### StopMusic()
Like the name of the method suggests can you use this method to stop the background music from playing. **NOT pause!**

<!-- ```csharp
public async Task StopMusic()
{
	await SoundService.StopMusic(); 
}
``` -->

```csharp
StopRect = new()
{ // Button to stop the currenty playing track
	X = 0,
	Y = 600,
	Width = 100,
	Height = 100,
	Fill = "red",
	OnClick = (args) => SoundService.StopMusic() // When clicked, the music is stopped
};
```




