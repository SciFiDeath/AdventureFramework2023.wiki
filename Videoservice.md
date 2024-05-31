# Implementing Videos

This service has to be used if you want to play and accurately place videos in our game. Until now, you can only use this service for **one video at a time!**



## Methods of the videoserice:
- `VideoService.PlaceVideo(string x, string y, string height, string width, string src)` - Places a Video like an `[Element]`
- `VideoService.PlayVideo()` - Plays the video
- `VideoService.PauseVideo()` - Pauses the video
- `LetFinish()` - Waits until the video has finished playing

You could for example add these functions to the OnClick property of an Element, I make an example for every method.


### PlaceVideo()
The first step to do when you want to implement a video is to properly place it. This works with the same attributes as an `[Element]`, and also behaves like it when you change the window size of your browser. When adressing the source (`string src`), link it to a `.mp4` file. 
```csharp
Place = new()
{
	X = 0,
	Y = 0,
	Width = 100,
	Height = 100,
	Fill = "red",
	OnClick = (args) => _ = VideoService.PlaceVideo("200", "200", "500", "500", "/videos/axel f.mp4")
};
```

### PlayVideo() & PauseVideo()
Like the names of these two methods suggest, their sole purpose is to pause and resume the video.
```csharp
control= new()
{
	X = 0,
	Y = 0,
	Width = 100,
	Height = 100,
	Fill = "red",
	OnClick = (args) => _ = VideoService.PlayVideo();
	OnClick = (args) => _ = VideoSerivce.PauseVideo();
};
```


### Letfinish()
When this method is called, it waits until the video has finished playing. I reccommend to wrap it in another method that also includes the code you want to run after the video finishes:
```csharp
public async Task AfterFinished()
{
	await VideoService.LetFinish(); // Wait until the video finishes,
	Console.WriteLine("Finished"); // then do something
}
```