# Documentation

Between a recording and a picture stands the frame, and these pages describe it from both
ends: what goes in, and what a renderer finds in it.

| Page | What it answers |
|------|-----------------|
| [PANELS.md](PANELS.md) | The four panels — footprint, order-book heatmap, liquidation map, funding/OI divergence — and what each one puts in a frame |
| [DATASETS.md](DATASETS.md) | The recorded inputs: trades, order-book diffs, liquidations, funding and open interest, and the shapes they arrive in |
| [RENDERING.md](RENDERING.md) | Why a frame is a render data-model and not a draw call, and what a front-end is expected to do with one |
| [STREAMING.md](STREAMING.md) | Replaying a dataset against building it in one pass, and where the two are identical |
| [Cookbook.md](Cookbook.md) | Worked specs |
| [ARCHITECTURE.md](ARCHITECTURE.md) | The internals: how a dataset is folded into a frame |

Packages and first steps per language are at [xray.wickra.org](https://xray.wickra.org);
the panels themselves can be seen at [xray-web.wickra.org](https://xray-web.wickra.org).
Why the crates are cut the way they are is in [`../ARCHITECTURE.md`](../ARCHITECTURE.md).

## Editing the docs

`PANELS.md` is what other people's renderers are written against. A new or renamed array
is described there in the pull request that adds it, together with the frames in
[`../golden/`](../golden/README.md) and the drawing code in [`../web/`](../web/README.md).
The website lives in [wickra-xray-site](https://github.com/wickra-lib/wickra-xray-site).
