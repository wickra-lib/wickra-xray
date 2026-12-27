<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra X-Ray — a market-microstructure explorer: footprint, order-book heatmap, liquidation map, funding/OI divergence" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/ci.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-xray)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/npm.svg)](https://www.npmjs.com/package/wickra-xray)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/license.svg)](https://github.com/wickra-lib/wickra-xray#license)

# Wickra X-Ray — Node.js

---

**A free explorer that shows, historically, what only Wickra computes — for Node.js. `npm install wickra-xray` — prebuilt native binary, no system dependencies.**

Collect trades and book updates in Node.js, and make a picture of any stretch of them: this
package returns the numbers of a footprint, a liquidity heatmap or a liquidation map, and a
canvas or an SVG does the rest.

## Install

```bash
npm install wickra-xray     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

### Building from this repository (contributors)

```sh
npm install
npm run build
npm test
```

## Quick start

```js
const { Xray } = require("wickra-xray");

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
```

### Surface

```js
// The range for a slider, and the frame at its middle
const { from_ts, to_ts } = JSON.parse(xray.command('{"cmd":"bounds"}'));
const ts = Math.round((from_ts + to_ts) / 2);
const earlier = JSON.parse(xray.command(JSON.stringify({ cmd: "frame_at", ts })));
```

`new Xray("{}")` waits for a `set_spec`; a string that is no spec throws. From `command`
expect `{ ok: false, error }` instead, for example when nothing has been loaded. See
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/ARCHITECTURE.md#the-command-protocol)
for all commands.

## Benchmark

Four panels over 1 000 events keep the event loop busy for about 15 ms, over 10 000 for two
seconds, nearly all of it the heatmap. That belongs in a worker thread; a footprint alone,
2.8 ms, does not
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-xray/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://xray.wickra.org/api/node>
- **Example:** [`examples/node/frame.js`](https://github.com/wickra-lib/wickra-xray/blob/main/examples/node/frame.js)
- **A slider over a recording:** [STREAMING.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/STREAMING.md)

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

[napi-rs]: https://napi.rs
