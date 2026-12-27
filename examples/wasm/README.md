# Wickra X-Ray WASM examples

`frame.html` is X-Ray on one page without a framework: the module, two trades, and a table
in place of a canvas. The full front-end, with a canvas for each panel, is in
[`web/`](../../web/README.md).

## Build

```bash
wasm-pack build bindings/wasm --target web     # frame.html expects bindings/wasm/pkg
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Then open <http://localhost:8000/examples/wasm/frame.html>. It needs `http://`; opened from
the disk its script is blocked.

## Demos

| Demo | What it shows |
|------|---------------|
| `frame.html` | One footprint, as rows of price, bought and sold, and the frame below it. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — how to use the module from
  npm, where a bundler takes the place of `init()`.
- [`docs/RENDERING.md`](../../docs/RENDERING.md) — what to draw with each array.
