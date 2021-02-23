Async commands should be marked with `ICommandAsync` interface.

The `Main` method looks like the following:

```csharp
public static async Task<int> Main(string[] args)
{
    return await CommandLineParser.Default.ParseAndExecuteCommandAsync(args);
}
```

See [example](https://github.com/jden123/JustCli/tree/master/src/examples/JustCli.TestAppAsync).