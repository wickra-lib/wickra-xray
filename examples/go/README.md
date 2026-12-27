# Wickra X-Ray examples — Go

`frame.go` loads a recording of two trades into the [Go binding](../../bindings/go) and
prints one frame. Outside the released module the library has to be put where cgo looks:

```bash
cargo build -p wickra-xray-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_xray.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `frame.go` | The handler of a small order-flow server would look like its `main`. |
