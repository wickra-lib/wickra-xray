<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra X-Ray — a market-microstructure explorer: footprint, order-book heatmap, liquidation map, funding/OI divergence" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/ci.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-xray)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/license.svg)](https://github.com/wickra-lib/wickra-xray#license)

# Wickra X-Ray — R

---

**A free explorer that shows, historically, what only Wickra computes — for R. `install.packages("wickraxray", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

Binning trades by price and side is a few lines of `dplyr`; folding order-book updates into
a depth matrix is not. This package does both, and `image()` or `ggplot2` can draw what it
returns.

## Install

```r
install.packages("wickraxray", repos = "https://wickra-lib.r-universe.dev")
```

R 4.1 or later compiles a small C file, on Windows with Rtools, and gets the folding
library of this release from GitHub.

### Building from this repository (contributors)

```bash
cargo build -p wickra-xray-c --release
export WKXRAY_INC="$PWD/bindings/c/include" WKXRAY_LIB="$PWD/target/release"   # use it, fetch none
export LD_LIBRARY_PATH="$WKXRAY_LIB:$LD_LIBRARY_PATH"                          # PATH on Windows
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R
```

## Quick start

```r
library(wickraxray)

spec <- paste0(
  '{"dataset_ref":"mini","symbol":"AAA","panels":[',
  '{"kind":"footprint","price_bin":1.0,"bucket_ms":60000}]}'
)

xray <- wkxray_new(spec)
wkxray_command(xray, paste0(
  '{"cmd":"load","dataset":{"trades":[',
  '{"ts":1000,"price":100.4,"qty":2.0,"side":"buy"}]}}'
))
cat(wkxray_command(xray, '{"cmd":"frame"}'), "\n")
cat(wkxray_version(), "\n")
```

### API

The frame is JSON; `jsonlite::fromJSON` makes vectors and matrices of its arrays. Timestamps
are milliseconds, so paste them with `format(ts, scientific = FALSE)`. `wkxray_new` stops
on a spec it cannot read; a command that fails says so in the string, `"ok":false`. The
commands: [ARCHITECTURE.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

All four panels over 1 000 events: about 15 ms in the core, and twice that here, because the
package asks for the length of the frame before the frame
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-xray/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://xray.wickra.org/api/r>
- **Example:** [`examples/r/frame.R`](https://github.com/wickra-lib/wickra-xray/blob/main/examples/r/frame.R)
- **Columns a recording needs:** [DATASETS.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/DATASETS.md#streams)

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
