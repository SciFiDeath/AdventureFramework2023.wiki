# Implementing SFX (sound effects) and background tracks

This service has to be used if you want to change the music in the game, or if you want to play a sfx effect. To use it in your minigame, simply add `using Framework.Sound;` at the beginning of the C# code of your minigame. 


## Methods of the sound service:
To use these methods, I reccommend to make own methods in your minigame class. Now you can add this function to the `onclick` parameter of an Element, I make an example for every method.
As for the audio file, i reccomend to use `.wav` files. 

### PlayAudio()
As expected, you can use this method to play SFX sounds, it supports only one at the time tho.
```csharp
public async Task PlayAudio(string path)
	{
		await SoundService.PlaySound(path); 
	}
```
```csharp
Sfx = new()
	{ // Button for playing sound effect 
	X = 0,
	Y = 400,
	Width = 100,
	Height = 100,
	Fill = "yellow",
	OnClick = (args) => _ = PlayAudio("/audio/ding.wav") // When clicked, a 'ding' sound is played
};
```

### PlayMusic()
Works the same as the `PlayAudio`-Method, but the audiofile of the music is looping. That means that you should only add files that guarantee a smooth loop. If another music track is currently playing and you call this method, it replaces the one that is playing and starts from the beginning.
```csharp
public async Task PlayMusic(string path)
	{
		await SoundService.PlayMusic(path); 
	}
```

```csharp
Track = new()
{ // Button for playing second track
	X = 0,
	Y = 200,
	Width = 100,
	Height = 100,
	Fill = "blue",
	OnClick = (args) => _ = PlayMusic("/audio/doom-soundtrack.wav") // When clicked, the Backgroundtrack is played 
};
```
### StopMusic()
Like the name of the method suggests can you use this method to stop the background music from playing. **NOT pause!**

```csharp
public async Task StopMusic()
{
	await SoundService.StopMusic(); 
}
```

```csharp
StopRect = new()
{ // Button to stop the currenty playing track
	X = 0,
	Y = 600,
	Width = 100,
	Height = 100,
	Fill = "red",
	OnClick = (args) => _ = StopMusic() // When clicked, the music is stopped
};
```




