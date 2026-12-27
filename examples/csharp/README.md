# Wickra X-Ray examples — C#

`Frame/Program.cs` asks the [C# binding](../../bindings/csharp) for the footprint of two
trades. The project copies the native library from `target/release`, so make it first:

```bash
cargo build -p wickra-xray-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Frame
```

## The examples

| Example | What it does |
|---------|--------------|
| `Frame/Program.cs` | Prints the frame as JSON, ready to be deserialized into a class of your own. |
