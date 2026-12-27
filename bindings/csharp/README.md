<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra X-Ray — a market-microstructure explorer: footprint, order-book heatmap, liquidation map, funding/OI divergence" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/ci.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-xray)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/nuget.svg)](https://www.nuget.org/packages/Wickra.Xray)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/license.svg)](https://github.com/wickra-lib/wickra-xray#license)

# Wickra X-Ray — C#

---

**A free explorer that shows, historically, what only Wickra computes — for C#. `dotnet add package Wickra.Xray` — prebuilt native library, no system dependencies.**

Order-flow panels for a WPF, Avalonia or Blazor window. The arrays of a frame bind to your
own controls; which price level traded how much is worked out before they get there.

## Install

```bash
dotnet add package Wickra.Xray     # .NET 8 or later
```

The native folding code for Windows, Linux and macOS is inside the package.

### Building from this repository (contributors)

```bash
cargo build -p wickra-xray-c --release       # produces the native wickra_xray library
dotnet test bindings/csharp/WickraXray.Tests
dotnet run --project examples/csharp/Frame   # the runnable example
```

Both the test project and the example copy the native library next to their
output so the resolver finds it, on Windows, Linux and macOS. The package's
long description on NuGet is this file.

## Quick start

```csharp
using Wickra.Xray;

const string spec = """
{"dataset_ref":"m","symbol":"AAA",
"panels":[{"kind":"footprint","price_bin":1.0,"bucket_ms":60000}]}
""";

using var xray = new Xray(spec);
xray.Command("""{"cmd":"load","dataset":{"trades":[{"ts":1000,"price":100.4,"qty":2.0,"side":"buy"}]}}""");
string frame = xray.Command("""{"cmd":"frame"}""");
Console.WriteLine(frame); // price_bins [100], buy_vol [2], sell_vol [0]
```

For a slider, read its range with `bounds` and send `frame_at` with the value of `ts`; the
seven commands are named in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/ARCHITECTURE.md#the-command-protocol).
A spec that is no spec throws `ArgumentException`, everything later is reported as
`"ok":false`.

## Benchmark

About 2.8 ms in the core for a footprint over 10 000 events. `Command` folds twice, first for
the length of the JSON and then for the JSON, so a slider sees 5.6
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-xray/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://xray.wickra.org/api/csharp>
- **A frame of two trades:** [`Program.cs`](https://github.com/wickra-lib/wickra-xray/blob/main/examples/csharp/Frame/Program.cs)
- **The arrays of each panel:** [PANELS.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/PANELS.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-xray/blob/main/SECURITY.md>.

## Disclaimer

Wickra X-Ray is analysis software: it computes microstructure views over
historical and live market data. It is provided "as is", without warranty of any
kind, and is **not financial advice** — it places no orders. Trading carries risk
of loss; review the code and use at your own discretion.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-xray/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-xray/blob/main/LICENSE-MIT) at your option.
