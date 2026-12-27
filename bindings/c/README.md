<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra X-Ray — a market-microstructure explorer: footprint, order-book heatmap, liquidation map, funding/OI divergence" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/ci.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-xray)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/release.svg)](https://github.com/wickra-lib/wickra-xray/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/license.svg)](https://github.com/wickra-lib/wickra-xray#license)

# Wickra X-Ray — C / C++

---

**A free explorer that shows, historically, what only Wickra computes — for C / C++. `cargo build -p wickra-xray-c --release` — a prebuilt shared/static library plus a generated `wickra_xray.h`, no system dependencies.**

For a native chart: you bring the drawing code, OpenGL or Qt, and this library tells it
which cell of the heatmap has which intensity and how much was bought at which price.

## Install

```bash
# wickra-xray-c-<target>.tar.gz with header, shared and static library:
#   https://github.com/wickra-lib/wickra-xray/releases
# or from a checkout, into target/release/:
cargo build -p wickra-xray-c --release
```

A C++ class, `wickra::Xray` in
[`wickra_xray.hpp`](https://github.com/wickra-lib/wickra-xray/blob/main/bindings/c/include/wickra_xray.hpp),
is in the repository but not in the archives.

## Quick start

[`examples/c/frame.c`](https://github.com/wickra-lib/wickra-xray/blob/main/examples/c/frame.c) makes a footprint of two trades:

```c
/* A minimal C example: build a frame through the wickra-xray C ABI. */
#include <stdio.h>
#include <stdlib.h>

#include "wickra_xray.h"

static const char *SPEC =
    "{\"dataset_ref\":\"m\",\"symbol\":\"AAA\",\"panels\":["
    "{\"kind\":\"footprint\",\"price_bin\":1.0,\"bucket_ms\":60000}]}";

static const char *LOAD =
    "{\"cmd\":\"load\",\"dataset\":{\"trades\":["
    "{\"ts\":1000,\"price\":100.4,\"qty\":2.0,\"side\":\"buy\"},"
    "{\"ts\":1400,\"price\":101.8,\"qty\":0.5,\"side\":\"sell\"}]}}";

static const char *FRAME = "{\"cmd\":\"frame\"}";

/* Length-out protocol: learn the length, then read into a caller buffer.
   Returns a malloc'd NUL-terminated string the caller must free, or NULL. */
static char *run(WickraXray *xray, const char *cmd) {
    int len = wickra_xray_command(xray, cmd, NULL, 0);
    if (len < 0) {
        fprintf(stderr, "command failed: code %d\n", len);
        return NULL;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        return NULL;
    }
    wickra_xray_command(xray, cmd, buf, (size_t)len + 1);
    return buf;
}

int main(void) {
    WickraXray *xray = wickra_xray_new(SPEC);
    if (!xray) {
        fprintf(stderr, "failed to build xray\n");
        return 1;
    }

    char *loaded = run(xray, LOAD);
    if (!loaded) {
        wickra_xray_free(xray);
        return 1;
    }
    char *frame = run(xray, FRAME);
    if (!frame) {
        free(loaded);
        wickra_xray_free(xray);
        return 1;
    }

    printf("wickra-xray %s\n", wickra_xray_version());
    printf("loaded: %s\n", loaded);
    printf("frame: %s\n", frame);

    free(frame);
    free(loaded);
    wickra_xray_free(xray);
    return 0;
}
```

### Surface

```c
#include "wickra_xray.h"

WickraXray *wickra_xray_new(const char *spec_json);
void        wickra_xray_free(WickraXray *handle);
int32_t     wickra_xray_command(WickraXray *handle,
                                const char *cmd_json,
                                char *out, size_t cap);
const char *wickra_xray_version(void);
```

`"{}"` as the spec gives an X-Ray without panels, to be filled by `set_spec`; anything else
that is no spec gives `NULL`. While somebody drags a scrubber, keep one buffer and let it
grow when a frame does not fit:

```c
int32_t len = wickra_xray_command(x, cmd, buf, cap);         /* writes the frame if len < cap */
if (len >= 0 && (size_t)len >= cap) {
    cap = (size_t)len + 1;                                   /* one more for the NUL */
    buf = realloc(buf, cap);
    len = wickra_xray_command(x, cmd, buf, cap);             /* folds the frame again */
}
/* len < 0: -1 a null pointer, -2 cmd is not UTF-8, -3 a panic was caught */
```

Every call computes, also one that only asks for the length, so for a heatmap the kept
buffer halves the time. A command that cannot be done is answered with
`{"ok":false,"error":...}`. In what order a scrubber sends them:
[STREAMING.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/STREAMING.md#driving-the-scrubber).

### Header generation

```sh
# after a change to the ABI; CI fails when the header does not match
cbindgen --config cbindgen.toml --crate wickra-xray-c --output include/wickra_xray.h
```

## Benchmark

A footprint of 1 000 trades is folded in about 0.19 ms, all four panels over as many events
in about 15 ms: [BENCHMARKS.md](https://github.com/wickra-lib/wickra-xray/blob/main/BENCHMARKS.md).

## Documentation

- **C and C++ API page:** <https://xray.wickra.org/api/c>
- **Examples:** [`frame.c`, `frame.cpp` and the scrubbing tests](https://github.com/wickra-lib/wickra-xray/tree/main/examples/c)
- **From a frame to pixels:** [RENDERING.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/RENDERING.md#writing-your-own-renderer)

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

[cbindgen]: https://github.com/mozilla/cbindgen
