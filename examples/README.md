# Wickra X-Ray examples

A runnable "build a frame" example in every language. Each one builds an X-Ray
from the same spec (a single `footprint` panel), loads a two-trade inline dataset
(`buy 2.0 @ 100.4`, `sell 0.5 @ 101.8`) and prints the version and the frame.

## What every example prints

```text
wickra-xray 0.2.3
{"symbol":"AAA","cursor_ts":1400,"panels":[{"kind":"footprint","price_bins":[100.0,101.0],"buy_vol":[2.0,0.0],"sell_vol":[0.0,0.5]}]}
```

Read it as two rows: at 100 somebody bought two, at 101 somebody sold a half. All commands
are meant for the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q -p wickra-xray-example
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Works on `Dataset` and `XraySpec` instead of JSON commands. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-xray-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `frame.c` | `load`, then `frame`. |
| `frame.cpp` | The same two commands on a `wickra::Xray`. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-xray-c --release
dotnet run --project examples/csharp/Frame
```

| Example | What it does |
| --- | --- |
| `Frame/Program.cs` | Counts the panels of the frame it got. |

## Go — `examples/go/`

```bash
cargo build -p wickra-xray-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `frame.go` | Sends spec and trades as raw string constants. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/frame.R
```

| Example | What it does |
| --- | --- |
| `frame.R` | Three calls: `wkxray_new` and twice `wkxray_command`. |

## Java — `examples/java/`

```bash
cargo build -p wickra-xray-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
javac -cp bindings/java/target/classes examples/java/Frame.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Frame
```

| Example | What it does |
| --- | --- |
| `Frame.java` | Prints the frame; the X-Ray closes itself. |

## Python — `examples/python/`

```bash
pip install wickra-xray
python examples/python/frame.py
```

| Example | What it does |
| --- | --- |
| `frame.py` | Prints the frame and the number of its panels. |

## Node.js — `examples/node/`

`package.json` there points at `../../bindings/node`. Build that, then install:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/frame.js
```

| Example | What it does |
| --- | --- |
| `frame.js` | Loads the two trades from an object literal. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/frame.html
```

| Example | What it does |
| --- | --- |
| `frame.html` | Lists price, bought and sold volume in a table. |

## Example datasets

Two trades need no file. For a recording with all six streams, 24 seconds of them, take
[`../golden/data.json`](../golden/data.json), and one of [`../golden/specs/`](../golden/specs)
to look at it.
