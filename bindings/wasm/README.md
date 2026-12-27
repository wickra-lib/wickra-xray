<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra X-Ray — a market-microstructure explorer: footprint, order-book heatmap, liquidation map, funding/OI divergence" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/ci.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-xray)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/npm.svg)](https://www.npmjs.com/package/wickra-xray-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/license.svg)](https://github.com/wickra-lib/wickra-xray#license)

# Wickra X-Ray — WASM

---

**A free explorer that shows, historically, what only Wickra computes — for WASM. `npm install wickra-xray-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

This is what [xray-web.wickra.org](https://xray-web.wickra.org) runs on: the recording is
loaded into the page once, and every move of the slider folds a new frame on the visitor's
own machine. The panels are built one after the other, which changes the time they take and
not what is in them.

## Install

```bash
npm install wickra-xray-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # into pkg/; without a bundler, await init() before use
```

## Quick start

```js
import { Xray, version } from "wickra-xray-wasm";

const spec = JSON.stringify({
  dataset_ref: "mini", symbol: "AAA",
  panels: [{ kind: "footprint", price_bin: 1.0, bucket_ms: 60000 }],
});

const xray = new Xray(spec);
xray.command(JSON.stringify({ cmd: "load", dataset: {
  trades: [{ ts: 1000, price: 100.4, qty: 2.0, side: "buy" }],
}}));
const frame = JSON.parse(xray.command(JSON.stringify({ cmd: "frame" })));

console.log(frame.symbol, frame.cursor_ts);
console.log(version());
```

### API

Send `bounds` for the ends of the slider and `frame_at` while it moves. A recording stays in
the module's memory until `xray.free()`. The constructor throws on a bad spec, `command`
answers `{ ok: false, error }`; the full list is in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

There is no browser figure. Natively a footprint over 1 000 trades takes about 0.19 ms and
all four panels about 15, so for the heatmap fold on `requestAnimationFrame`, not on every
`input` event
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-xray/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://xray.wickra.org/api/wasm>
- **The front-end built on it, in Vue:** [`web/`](https://github.com/wickra-lib/wickra-xray/tree/main/web)
- **A single page without a build step:** [`examples/wasm/frame.html`](https://github.com/wickra-lib/wickra-xray/blob/main/examples/wasm/frame.html)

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
