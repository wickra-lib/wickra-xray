<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra X-Ray — a market-microstructure explorer: footprint, order-book heatmap, liquidation map, funding/OI divergence" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/ci.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-xray)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/pypi.svg)](https://pypi.org/project/wickra-xray/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/license.svg)](https://github.com/wickra-lib/wickra-xray#license)

# Wickra X-Ray — Python

---

**A free explorer that shows, historically, what only Wickra computes — for Python. `pip install wickra-xray` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

Order flow in a notebook: `imshow` for the heatmap, `barh` for the footprint. The matrices
behind them are what this package makes from recorded trades and book updates.

## Install

```bash
pip install wickra-xray     # CPython 3.9 or newer; bring your own plotting library
```

### Building from this repository (contributors)

```sh
maturin develop --release
pytest -q
```

## Quick start

```python
import json
from wickra_xray import Xray

spec = json.dumps({
    "dataset_ref": "mini", "symbol": "AAA",
    "panels": [{"kind": "footprint", "price_bin": 1.0, "bucket_ms": 60000}],
})

xray = Xray(spec)
xray.command(json.dumps({"cmd": "load", "dataset": {
    "trades": [{"ts": 1000, "price": 100.4, "qty": 2.0, "side": "buy"}],
}}))
frame = json.loads(xray.command(json.dumps({"cmd": "frame"})))
print(frame["symbol"], frame["cursor_ts"])
```

### Surface

```python
panel = frame["panels"][0]
plt.barh(panel["price_bins"], panel["buy_vol"])
plt.barh(panel["price_bins"], [-v for v in panel["sell_vol"]])
```

A spec that cannot be read raises `ValueError`. A command never does; it returns a dict
with `"ok": False` when it cannot be done. `frame_at` and `bounds` let you step through the
recording, and the rest is in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

100 000 trades become a footprint in about 33 ms. A heatmap has a cell for every time
column and price row, so it is the size of the picture that decides there
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-xray/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://xray.wickra.org/api/python>
- **Example:** [`examples/python/frame.py`](https://github.com/wickra-lib/wickra-xray/blob/main/examples/python/frame.py)
- **What each matrix means:** [PANELS.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/PANELS.md)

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

[PyO3]: https://pyo3.rs
[maturin]: https://www.maturin.rs
