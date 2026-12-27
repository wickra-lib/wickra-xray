# Wickra X-Ray examples — R

`frame.R` shows the JSON behind a footprint plot, made by the
[R package](../../bindings/r). To run it on the code of this checkout:

```bash
cargo build -p wickra-xray-c --release
export WKXRAY_INC="$PWD/bindings/c/include" WKXRAY_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKXRAY_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/frame.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `frame.R` | `barplot` of `buy_vol` against `price_bins` would be the picture to it. |
