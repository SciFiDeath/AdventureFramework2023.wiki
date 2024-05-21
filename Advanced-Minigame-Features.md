## GameLoop

If you need some action to be executed all the time, you can use the `GameLoop` method. It is a virtual method of `MinigameDefBase` that you can override to implement your own game loop.

### Example

```cs
public override async Task GameLoop(CancellationToken token)
{
    while (true)
    {
        // Do something
        await Task.Delay(1000);
        token.ThrowIfCancellationRequested();
    }
}
```

The `GameLoop` method is called when the minigame is started and runs until the minigame is stopped. It is called in a separate thread, so you can use blocking operations like `Task.Delay` without blocking the UI.

The `CancellationToken` is a parameter that is very important. It is used to stop the game loop when the minigame is finished. If you don't check the token, the game loop will continue running even after the minigame is stopped.

If you have a loop in the GameLoop, you MUST check the token at some point. This can be done in two ways:

1.  By calling `token.ThrowIfCancellationRequested();` at the beginning of the loop. This will throw an exception if the token is canceled, which will stop the loop. This is the preferred way, as it is simpler and more readable.
2.  By checking the token manually and breaking the loop if it is canceled. This works fine, but it is unnecessarily long. You can check if the loop should be stopped by calling `token.IsCancellationRequested`. This property returns `true` if the loop should be stopped.

### Useful Methods

-   `Task.Delay(int milliseconds)`: You can use this method to pause the loop for a certain amount of time. This is useful if you want to execute some code every second, for example. The parameter is the amount of time to wait in milliseconds. If you want to wait for a second, you can call `await Task.Delay(1000);`.

## AfterInit

The `AfterInit` method is called after the minigame is initialized. You can use this method to do some setup that requires the minigame to be fully initialized.

### Example

```cs
public override void AfterInit()
{
    // Do something
}
```
