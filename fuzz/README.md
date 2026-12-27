# Fuzzing Wickra X-Ray

Recordings have gaps, duplicate levels and events out of order, and a price bin can be set
absurdly small. With [cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) these
targets make such recordings by the thousand and fold them.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as a spec, JSON and TOML, and as a config. |
| `dataset_parse` | Arbitrary bytes as a recording. |
| `build_frame` | A spec, a recording and a cursor, all three made up, folded into a frame. |
| `book_fold` | Any sequence of snapshots and diffs, applied to an order book that is then asked for its levels. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu dataset_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu build_frame
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu book_fold
```

They go on until something breaks. The CI job sets a limit:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```
