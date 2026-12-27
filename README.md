<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra X-Ray — a market-microstructure explorer: footprint, order-book heatmap, liquidation map, funding/OI divergence" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/built-on.svg)](https://github.com/wickra-lib/wickra)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/ci.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codeql.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-xray)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/release.svg)](https://github.com/wickra-lib/wickra-xray/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/crates.svg)](https://crates.io/crates/wickra-xray)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/pypi.svg)](https://pypi.org/project/wickra-xray/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/npm.svg)](https://www.npmjs.com/package/wickra-xray)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/nuget.svg)](https://www.nuget.org/packages/Wickra.Xray)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-xray)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-xray-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-xray)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/best-practices.svg)](https://www.bestpractices.dev/projects/18849)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/provenance.svg)](https://github.com/wickra-lib/wickra-xray/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/docs.svg)](https://xray.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/verified.svg)](golden/)
[![Live demo](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/live-demo.svg)](https://live.wickra.org)

---

**A free explorer that shows, historically, what only Wickra computes — footprint, order-book heatmap, liquidation map and funding/OI divergence.**

Look at it first: **[xray-web.wickra.org](https://xray-web.wickra.org)** draws all four panels
in the browser. How to build frames in your own language is on
[xray.wickra.org](https://xray.wickra.org); indicators over candles, which this is not, are
at [docs.wickra.org](https://docs.wickra.org).

Wickra X-Ray is one data-driven core, [`wickra-xray-core`](crates/wickra-xray-core): a serde
`XraySpec` is folded over a recorded dataset — trades, order-book diffs, funding
and open interest — into **render data-models** (`XrayFrame`), never renderer
commands. The frames carry the four microstructure panels; a front-end just
draws them. The parallel (rayon) and sequential (the WASM fallback) builds are
**byte-for-byte identical**.

Because the frame is **data, not code**, the exact same output crosses the C ABI
and WASM unchanged. The core is exposed as a **JSON-over-C-ABI data API**
(`Xray::command`) in **Rust, Python, Node.js, WASM, C, C++, C#, Go, Java and R**,
and a **web** front-end (Vue + Canvas, in [`web/`](web/README.md)) renders the frames in
the browser.

- **Footprint** — traded volume per price bin, split by aggressor side.
- **Order-book heatmap** — resting liquidity over a time × price grid.
- **Liquidation map** — liquidation events clustered by price bin.
- **Funding / OI divergence** — funding, open interest and price on one time axis.

```rust
use wickra_xray_core::{build_frame, Dataset, Xray, XraySpec};

// The full window: fold the whole dataset and build every panel the spec names.
let spec: XraySpec = XraySpec::from_json(spec_json)?;
let mut dataset = Dataset::from_json(dataset_json)?;
dataset.sort();
let cursor = dataset.bounds().map_or(0, |(_, hi, _)| hi);
let frame = build_frame(&dataset, &spec, cursor)?;

// Scrubbing: the same spec and dataset, folded to any moment. `frame_at(t)`
// returns exactly what the full window would return over a dataset ending at t.
let mut xray = Xray::new(spec_json)?;
xray.command_json(&format!(r#"{{"cmd":"load","dataset":{dataset_json}}}"#))?;
let earlier = xray.command_json(r#"{"cmd":"frame_at","ts":1700000000000}"#)?;
```

## Status

**0.2.4 — the current release.** The four panels, the scrubber and the web renderer work;
`cargo install wickra-xray` gives you the command line tool. [ROADMAP.md](ROADMAP.md) has
what is done, what is open and what is not planned.

## Documentation

- [Architecture](ARCHITECTURE.md) — how a recording becomes a frame, and who may call it.
- [Panels](docs/PANELS.md) — what each of the four puts into a frame, array by array.
- [Datasets](docs/DATASETS.md) — the six streams you can load, and the units they come in.
- [Rendering](docs/RENDERING.md) and [streaming](docs/STREAMING.md) — for whoever draws the frames, still or while somebody drags the cursor.
- [Cookbook](docs/Cookbook.md) — specs to start from.

## Quickstart

```bash
# Build a frame from a spec + a recorded dataset, raw XrayFrame JSON
# (the same bytes every binding returns):
cargo run -p wickra-xray -- --spec golden/specs/footprint.json --stdin --format json < golden/data.json

# Human-readable summary of the frame:
cargo run -p wickra-xray -- --spec golden/specs/multi_panel.json --stdin < golden/data.json
```

```text
GOLD @ cursor 24000 (4 panels)
[0] footprint - 4 bins; top |delta|: 100: buy 4 sell 5.5 (d -1.5), 99: buy 2 sell 1 (d 1), 101: buy 6 sell 5 (d 1)
[1] book_heatmap - 13x8 grid; peak intensity 10
[2] liquidation_map - 3 events; biggest cluster bin 102 (qty 5)
[3] funding_oi_divergence - 13 buckets; last funding 0.00008246 oi 740 price 99.68639501
```

The `--spec` file is an `XraySpec`; the dataset is read from `--stdin` (a JSON
`Dataset`) or from a `--data` file.

## XraySpec / panels

A spec is a JSON (or TOML) document: a `symbol`, an optional time window
(`from_ts` / `to_ts`), and a list of `panels`. Each panel names a `kind` and its
parameters; the frame returns one `PanelData` per spec panel, in order.

```json
{
  "dataset_ref": "gold",
  "symbol": "GOLD",
  "panels": [
    { "kind": "footprint", "price_bin": 1.0, "bucket_ms": 60000 },
    { "kind": "book_heatmap", "price_bin": 0.5, "bucket_ms": 2000, "depth_levels": 8 },
    { "kind": "liquidation_map", "price_bin": 1.0 },
    { "kind": "funding_oi_divergence", "bucket_ms": 2000 }
  ]
}
```

- **Panels** (`kind`): `footprint`, `book_heatmap`, `liquidation_map`, `funding_oi_divergence`.
- **Frame** — `XrayFrame { symbol, cursor_ts, panels }`; each `PanelData` is a render data-model (price bins, intensity matrices, event lists), never a draw command.

## Scrubbing through time

The frame is addressable in time. `frame` builds the full window; `frame_at(ts)`
folds only up to a cursor — the scrubber path a front-end drives as the user
drags through history. `frame_at(to_ts)` reproduces `frame` byte-for-byte, and
every panel's arrays stay length-aligned and monotonic on their axis.

## Use in any language

Load a recording once, then ask for as many frames as you like. In Python:

```python
from wickra_xray import Xray
x = Xray('{"dataset_ref":"m","symbol":"AAA","panels":['
         '{"kind":"footprint","price_bin":1.0,"bucket_ms":60000}]}')
x.command('{"cmd":"load","dataset":{"trades":[...]}}')
frame = x.command('{"cmd":"frame"}')  # JSON XrayFrame
```

For a page that draws the frames take [WebAssembly](bindings/wasm/README.md), for a server
that sends them [Node.js](bindings/node/README.md), [Go](bindings/go/README.md),
[Java](bindings/java/README.md) or [C#](bindings/csharp/README.md), for a desktop chart
[C and C++](bindings/c/README.md), and for a notebook [Python](bindings/python/README.md)
or [R](bindings/r/README.md). In Rust the crate is `wickra-xray-core`.

## Project layout

```
crates/wickra-xray-core    the data-driven core (XraySpec, Dataset, panels, build_frame, command_json)
crates/xray-cli     the CLI (bin: wickra-xray)
crates/wickra-xray-bench   criterion benchmarks
bindings/{python,node,wasm,c,go,csharp,java,r}   the ten-language surface
web/                the Vue + Canvas browser renderer (over the WASM binding)
golden/             a deterministic dataset, specs, and byte-exact expected frames
fuzz/               cargo-fuzz targets (spec_parse, dataset_parse, build_frame, book_fold)
examples/           one runnable "build a frame" example per language
```

## Building everything from source

The Rust core, the CLI and the WASM package build from the workspace; each
binding has its own toolchain and builds on its own.

```bash
# Rust core, CLI, C ABI, WASM crate
cargo build --workspace --all-features

# The fuzz crate is a detached workspace (cargo-fuzz builds it with sanitizer
# flags on nightly), so --workspace does not reach it.
cargo check --manifest-path fuzz/Cargo.toml

# Python: an abi3 wheel via maturin
python -m venv .venv && . .venv/bin/activate
pip install maturin pytest
maturin develop --release -m bindings/python/Cargo.toml

# Node.js: a native addon via napi-rs
( cd bindings/node && npm ci && npm run build )

# WASM: a browser/bundler package via wasm-pack
wasm-pack build bindings/wasm --target bundler --out-dir pkg

# C ABI: the cdylib and staticlib every non-native binding links against
cargo build -p wickra-xray-c --release

# C / C++: the example harness, which is also the header smoke test
cmake -S examples/c -B examples/c/build && cmake --build examples/c/build

# C# / Go / Java / R link the C ABI above; each needs it built first
( cd bindings/csharp && dotnet build )
( cd bindings/go && go build ./... )
( cd bindings/java && mvn -q package )
R CMD INSTALL bindings/r

# The web front-end that renders the frames
( cd web && npm ci && npm run build )
```

The R package resolves the C ABI itself: `configure` downloads the
`wickra-xray-c-<triple>.tar.gz` asset matching its version and bundles the
shared library. Set `WKXRAY_INC` and `WKXRAY_LIB` to build against a locally
built one instead.

## Testing

```bash
# The core, in both build paths — they must agree byte for byte
cargo test --workspace --all-features
cargo test --workspace --no-default-features

cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo clippy --workspace --all-targets --no-default-features -- -D warnings
cargo fmt --all --check
cargo deny check

# Per binding
"$(pwd)/.venv/bin/python" -m pytest bindings/python/tests -q
( cd bindings/node && npm test )
( cd bindings/go && go test ./... )
( cd bindings/java && mvn -q test )
( cd bindings/csharp && dotnet test )
Rscript bindings/r/tests/run_tests.R
Rscript bindings/r/tests/golden.R          # golden parity: run from the repo root
ctest --test-dir examples/c/build --output-on-failure

# Fuzzing (nightly)
cargo +nightly fuzz run spec_parse -- -max_total_time=30
```

One recording of 24 seconds and five specs are kept in [`golden/`](golden/), and each
binding has to return the stored frame for every spec **byte for byte**. Regenerating the
frames is
the bless loop in [`golden/README.md`](golden/README.md), and the diff is meant
to be read before it is committed.

## Requirements

- **Rust** ≥ 1.87 (workspace MSRV; the Node binding needs ≥ 1.88).
- Binding toolchains as needed: Node ≥ 22, Python ≥ 3.9, a C toolchain, .NET 8,
  JDK 22+, Go 1.23, R ≥ 4.1 — see each `bindings/<lang>/README.md`.

## Benchmarks

A footprint over 10 000 events takes about 2.8 ms, over 100 000 about 33 ms. The heatmap is
what costs: with all four panels 1 000 events take about 15 ms and 10 000 about two
seconds, less with a coarser `bucket_ms` or `price_bin`
([BENCHMARKS.md](BENCHMARKS.md)).

## Ecosystem

X-Ray needs a recording and draws nothing itself, which leaves room on both sides:

- [**wickra-exchange**](https://github.com/wickra-lib/wickra-exchange) — connects to ten
  exchanges and delivers trades, books, funding, open interest and liquidations.
- [**wickra-timemachine**](https://github.com/wickra-lib/wickra-timemachine) — rewinds a
  whole market to a moment, every symbol of it; X-Ray looks deeper into one.
- [**wickra-terminal**](https://github.com/wickra-lib/wickra-terminal) — the live view of
  a market, where this is the historical one.

The rest is at [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Commits are signed and in English; open a PR against `main`.

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). Report
vulnerabilities privately — never in a public issue.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra X-Ray is analysis software: it computes microstructure views over
historical and live market data. It is provided "as is", without warranty of any
kind, and is **not financial advice** — it places no orders. Trading carries risk
of loss; review the code and use at your own discretion.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-xray">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-xray/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-xray/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-xray star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/star-history.svg">
</p>
