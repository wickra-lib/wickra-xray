<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra X-Ray — a market-microstructure explorer: footprint, order-book heatmap, liquidation map, funding/OI divergence" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/ci.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-xray)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-xray-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/license.svg)](https://github.com/wickra-lib/wickra-xray#license)

# Wickra X-Ray — Go

---

**A free explorer that shows, historically, what only Wickra computes — for Go. `go get github.com/wickra-lib/wickra-xray-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

An API that serves order flow: keep the recordings on the server, fold the window a client
asks for, and send a frame of a few kilobytes instead of the trades behind it.

## Install

```bash
go get github.com/wickra-lib/wickra-xray-go     # builds with cgo, needs a C compiler
```

The folding code is linked from the module's own `lib/` folder. On Windows deploy
`wickra_xray.dll` from there with your server.

### Building from this repository (contributors)

```bash
cargo build -p wickra-xray-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_xray.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

```go
package main

import (
	"encoding/json"
	"fmt"

	wickra "github.com/wickra-lib/wickra-xray-go"
)

func main() {
	spec := `{"dataset_ref":"mini","symbol":"AAA","panels":[{"kind":"footprint","price_bin":1.0,"bucket_ms":60000}]}`
	x, err := wickra.New(spec)
	if err != nil {
		panic(err)
	}
	defer x.Close()

	load, _ := json.Marshal(map[string]any{"cmd": "load", "dataset": map[string]any{
		"trades": []map[string]any{{"ts": 1000, "price": 100.4, "qty": 2.0, "side": "buy"}},
	}})
	x.Command(string(load))

	frame, _ := x.Command(`{"cmd":"frame"}`)
	fmt.Println(frame)
	fmt.Println(wickra.Version())
}
```

A handle holds one recording, so give every symbol its own. `err` tells of a broken call; a
command that makes no sense, `frame` before `load` for instance, comes back as
`{"ok":false,"error":...}`. The others:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

The footprint grows with the trades, about 33 ms for 100 000. With the heatmap in the spec
10 000 events already take the core two seconds, and `Command` asks for each frame twice, so
choose `bucket_ms` and `price_bin` for the width of the picture
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-xray/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://xray.wickra.org/api/go>
- **Example:** [`examples/go/frame.go`](https://github.com/wickra-lib/wickra-xray/blob/main/examples/go/frame.go)
- **How a recording has to look:** [DATASETS.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/DATASETS.md)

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
