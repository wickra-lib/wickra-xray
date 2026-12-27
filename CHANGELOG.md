# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-exchange` =0.2.3 ->
  =0.2.4 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux and Windows; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs say what this repository has.** The npm WebAssembly package is
  wasm-pack's bundler build without `init()`; the jar and the NuGet package bring the
  native library; the release archives carry the C header, not the C++ one. The C, C#,
  Java and R pages say that a call which asks for the length folds the frame as well.
- **Dependency updates from Dependabot (#211-#215):** `vite` 8.4.5, `vue` 3.5.46,
  `@vitejs/plugin-vue` 6.0.11 and `vue-tsc` 3.3.14 in the web front-end,
  `@napi-rs/cli` 3.11.1 in the Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0 and
  twelve GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230,
  `pin-project-lite` 0.2.19 and `ecdsa` 0.17.1:** `cargo deny check` failed on the
  advisories of `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the
  yanked `serde` 1.0.229 and `ecdsa` 0.17.0.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-exchange` =0.2.2 ->
  =0.2.3 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
  The jar is no longer attached to the page as well; it lives on Maven
  Central with its signatures.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-exchange` =0.2.1 ->
  =0.2.2 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 99 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Maven, npm): 4 pull
  requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; use setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **url 2.5.9** in the lockfile, for RUSTSEC-2026-0592: a stack overflow in
  `Url::origin()` on nested `blob:` URLs.
- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.
- **quinn-proto 0.11.19** in the lockfile, for RUSTSEC-2026-0523 and
  RUSTSEC-2026-0524: a `MAX_STREAM_DATA` frame could open streams beyond the
  limit, and a long Retry token could panic or exhaust memory in a QUIC client.
- **quinn-udp 0.5.16** in the lockfile, for RUSTSEC-2026-0538: the receive loop
  could spin after a truncated datagram.

## [0.2.1] - 2026-10-28

A maintenance release: X-Ray and its bindings are unchanged. It ships the
security fixes in the dependency tree.

### Added

- **The web renderer is served at xray-web.wickra.org.** CI builds it and
  publishes it through a signed `pages` branch that Cloudflare Pages deploys,
  without a Cloudflare token in the repository.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release, reached through the family crates; the `2.0` requirement already
  admitted it. It adds `RunningDrawdown` and updates `MaxDrawdown` in amortised
  O(1) with the same values; nothing here computes differently.
- **The family pins follow the owners' releases.** `wickra-exchange` =0.2.0 ->
  =0.2.1 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **MSRV 1.87** (was 1.86) for the workspace; the Node binding stays at 1.88.
  wickra-exchange reaches `crypto-bigint` and `ctutils` through `p256`, and the
  releases that fix RUSTSEC-2026-0387 and RUSTSEC-2026-0385 require Rust 1.87.
  Every earlier crypto-bigint 0.7 release is yanked, so a fresh resolve could no
  longer build on 1.86.
- **napi 3.15.0 with napi-derive 3.6.13** for the Node binding, moved together
  with napi-derive-backend 6.1.6, napi-build 2.6.0 and napi-sys 3.4.1; the pair
  Dependabot proposed on its own did not compile. `@napi-rs/cli` 3.10.8 builds
  it. All five keep the binding's Rust 1.88 floor.
- **pyo3 0.30.1** for the Python binding, and serde_json 1.0.154. pyo3 0.30
  drops Python 3.8, which the wheels never supported: they still need Python 3.9
  or later.
- **central-publishing-maven-plugin 0.12.0** publishes the Java binding.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.
- **The documentation describes X-Ray as it is:** no indicator resolver yet,
  so it no longer claims to run over the core's 514 indicators.

### Security

- **crypto-bigint 0.7.9, ctutils 0.4.6 and tokio 1.53.3** in the lockfile, for
  RUSTSEC-2026-0387, RUSTSEC-2026-0385 and RUSTSEC-2026-0386.
- **rustls 0.23.46** in the lockfile, for RUSTSEC-2026-0346 to RUSTSEC-2026-0349:
  TLS secrets in the `Debug` output of client session values, application data
  sent to the outer server after an ECH rejection, Brotli certificate
  decompression allocating before authentication, and a ServerHello downgrade to
  classical key exchange.
- **rustls-webpki 0.103.16 and webpki-roots 1.0.10** in the lockfile, for
  RUSTSEC-2026-0382 and RUSTSEC-2026-0381: certificates chaining through the
  distrusted emSign intermediates are refused.

## [0.2.0] - 2026-10-06

A follow-up release on the wickra 2.0 family.

### Changed

- **Built on wickra 2.0 and wickra-exchange 0.2.0.** `wickra-core` 2.0, the
  formula-audit release of the indicator core, arrives through wickra-exchange;
  the exact pin on `wickra-exchange` moves from =0.1.8 to =0.2.0; every tracked
  lockfile follows. Indicators the audit corrected return the values of their
  published definitions; wickra's changelog lists them, with the warmup changes
  and the new defaults.

## [0.1.8] - 2026-09-27

A follow-up release: the explorer and its bindings are unchanged. It keeps the
family's exact pins in step with wickra-backtest 0.1.9.

### Changed

- **The wickra-backtest pin follows 0.1.9.** The exact pin on
  `wickra-backtest-core` moves from =0.1.8 to =0.1.9 in the workspace
  declarations -- a declaration no workspace member uses yet, so no lockfile
  changes.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The web front-end's toolchain lock follows the family line:** rolldown
  1.2.11 and `@oxc-project/types` 0.151.0, as in wickra-playground and
  wickra-terminal. vite stays at its declared 8.3 line.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

## [0.1.7] - 2026-09-24

A release-pipeline release: the explorer and its bindings are the same as in
0.1.6. 0.1.6 was finished by the Maven pre-check's re-run path, which built its
Java artefacts without the release profile, so its GitHub Release carries the
main jar but not the sources and javadoc jars 0.1.5 carried. GitHub Releases
cannot be changed once published; 0.1.7 is the complete one.

### Fixed

- **A release finished by a re-run keeps its sources and javadoc jars.** When
  Maven Central already has the version, the Java job skips the deploy and
  builds the jars for the release page itself. That build ran without the
  release profile, which is what attaches the sources and javadoc jars, so the
  page lacked the two that a normal release carries. It now builds with the
  profile; signing and upload lie past the package phase and do not run.

## [0.1.6] - 2026-09-24

A follow-up release: the explorer and its bindings are unchanged. It pins
wickra-exchange 0.1.8, the release that makes exchange's R package build on
r-universe's WebAssembly target and its release pipeline re-runnable.

### Changed

- **Built on wickra-exchange 0.1.8.** The exact pin on `wickra-exchange` moves
  from =0.1.7 to =0.1.8, and every tracked lockfile follows. Nothing in
  exchange's Rust API changed between the two; 0.1.8 fixes its R package's
  WebAssembly build and its Maven Central step.

### Fixed

- **A release can be finished by a re-run once Maven Central has the bundle.**
  The Java job looks the version up on repo1.maven.org before deploying and
  skips the deploy when it is there, building the jar instead. Central can take
  longer to publish than the plugin polls for; the deploy then fails after the
  bundle was accepted, the jobs behind it -- build provenance and the GitHub
  Release -- are skipped, and a re-run used to fail on the duplicate. The same
  pre-check the family's other release workflows carry.

## [0.1.5] - 2026-09-23

A maintenance release: the explorer and its bindings are unchanged. It publishes
the refreshed dependency tree and toolchain pins.

### Added

- **The Node binding reports which artifact it loaded.** The loader generated
  by `@napi-rs/cli` 3.10.4 exports `__napiBindingTarget` -- `'native'` for the
  native addon, otherwise the WASI flavor it resolved -- and follows a
  `NAPI_RS_NATIVE_LIBRARY_PATH` override to a WASI loader instead of
  misreporting it as native. Typed in `index.d.ts`.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release, reached through `wickra-exchange`; nothing here names it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.1.7
  -> =0.1.8, `wickra-exchange` =0.1.6 -> =0.1.7 -- the exact pins this
  repository keeps on its siblings move to the versions those repositories
  release in the same train, and every tracked lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 120 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. The refresh itself changes no manifest. The
  count includes Dependabot's napi-group update.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `icu_collections`, `icu_locale_core`, `icu_normalizer`, `icu_normalizer_data`,
  `icu_properties`, `icu_properties_data`, `icu_provider`, `wasip2`,
  `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

### Fixed

- **The C# README no longer links a file that never existed.** Its contributors
  section named `bindings/csharp/WickraXray/README.md` as the description NuGet
  renders; the csproj packs `bindings/csharp/README.md` itself, and the link
  check reported the 404 on every run. The section now gives the build, test
  and example commands instead.

## [0.1.4] - 2026-09-18

### Changed

- **Family pins follow the owners' releases:** wickra-backtest-core =0.1.6 -> =0.1.7, wickra-exchange =0.1.5 -> =0.1.6. No code of this repository changes; the engine it links is the one those releases ship.
- **wickra-exchange 0.1.5 and wickra-backtest-core 0.1.6, from crates.io.** Both
  came from git -- "until its first crates.io release", which happened a while
  ago -- and the lock held an exchange commit five behind that repository's
  main. They are exact registry pins now like every sibling's, the lock follows
  and `cargo check --all-features` passes; the comments beside them say what is
  true today, including why no `wickra-core` line sits there.
- **The Python 3.9 CI row installs no pytest, and the others install a lock.**
  The binding test job ran `pip install maturin pytest` -- the only unpinned
  install left in the family -- while a hash-locked `ci-dev.txt` beside it
  pinned pytest 9.1.1, which 3.9 cannot install; the lock script already named
  the split files that did not exist. The locks are `ci-dev-py3.txt` (pytest
  9.1.1, 3.10 and up, and the example job) and `ci-dev-py39.txt` (maturin);
  the 3.9 row runs the four modules through
  `bindings/python/tests/run_without_pytest.py`. The golden test loops over
  the specs instead of parametrizing, and the `skipif` guards that waited for
  fixtures which landed long ago are gone.
- **The repository spells shared things the way the family does.** A cross-repo
  scan lined the 24 wickra-lib repositories up and this one also differed in:
  `@napi-rs/cli` ^3.7.4 against ^3.9.0, `vite` ^6.0.0 in `web/` where
  wickra-terminal's front-end says ^6.4.3, `dotnet-version: "8.0.x"` in the
  example job, and `examples/node` absent from Dependabot.

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **wickra-exchange 0.1.5 and wickra-backtest-core 0.1.6, from crates.io.** Both
  came from git -- "until its first crates.io release", which happened a while
  ago -- and the lock held an exchange commit five behind that repository's
  main. They are exact registry pins now like every sibling's, the lock follows
  and `cargo check --all-features` passes; the comments beside them say what is
  true today, including why no `wickra-core` line sits there.
- **The Python 3.9 CI row installs no pytest, and the others install a lock.**
  The binding test job ran `pip install maturin pytest` -- the only unpinned
  install left in the family -- while a hash-locked `ci-dev.txt` beside it
  pinned pytest 9.1.1, which 3.9 cannot install; the lock script already named
  the split files that did not exist. The locks are `ci-dev-py3.txt` (pytest
  9.1.1, 3.10 and up, and the example job) and `ci-dev-py39.txt` (maturin);
  the 3.9 row runs the four modules through
  `bindings/python/tests/run_without_pytest.py`. The golden test loops over
  the specs instead of parametrizing, and the `skipif` guards that waited for
  fixtures which landed long ago are gone.
- **The repository spells shared things the way the family does.** A cross-repo
  scan lined the 24 wickra-lib repositories up and this one also differed in:
  `@napi-rs/cli` ^3.7.4 against ^3.9.0, `vite` ^6.0.0 in `web/` where
  wickra-terminal's front-end says ^6.4.3, `dotnet-version: "8.0.x"` in the
  example job, and `examples/node` absent from Dependabot.

### Fixed

- **The pinned `uv` bootstrap could not verify its download.**
  `scripts/update-lockfiles.sh` named uv 0.12.14 but kept the release
  checksums of 0.12.13, so `WICKRA_BOOTSTRAP_UV=1` fetched the
  archive and then refused it. The pin and all four checksums now name
  0.12.15, taken from the release's `.sha256` files.

## [0.1.3] - 2026-09-15

### Security

- **rustls 0.23.45.** RUSTSEC-2026-0285: rustls accepted TLS 1.3 handshake
  messages sent at the wrong encryption level. The lock moves to the
  patched release; nothing in the code changes.

## [0.1.2] - 2026-09-13

### Fixed

- **The R package builds for WebAssembly on r-universe.** `configure`
  refused the wasm target outright, so the `wasm-release` job was red on every
  build. The r-universe wasm image ships cargo and emscripten, so `configure`
  now builds the C ABI staticlib from the release tag's source for
  `wasm32-unknown-emscripten` right there and links it into the package
  object, the way wickra and wickra-verify already did.
- **The exported R functions are documented.** `wkxray_new`, `wkxray_command`
  and `wkxray_version` carried roxygen comments but no generated `man/` pages,
  which `R CMD check` reported as a WARNING on every platform.

## [0.1.1] - 2026-09-11

### Changed

- The Wickra core the optional `live` feature resolves through moved from
  `0.9.9` to `1.0.4`. It arrives transitively: `wickra-exchange` is consumed
  from git, and the rev this repository pinned required the 0.9 line. Moving
  the rev forward moved the core with it, so a graph that reached for both no
  longer risks two incompatible majors.
- The Node binding's generated loader (`index.js`) was regenerated for
  `@napi-rs/cli` 3.9.0. A failed load now reports the whole chain of attempts
  through `error.cause` rather than only the last one, and the WASI environment
  variables changed meaning: `NAPI_RS_FORCE_WASI=true` keeps native as a lazy
  fallback instead of discarding it, and `NAPI_RS_WASI_FLAVOR` selects one
  generated flavour without crossing into another. The public surface
  (`index.d.ts`) is unchanged.
- Dependency updates: serde 1.0.229, thiserror 2.0.20, clap 4.6.6, pyo3 0.29.2,
  rust_decimal 1.43.0; JUnit 6.1.3 with the Maven compiler and surefire plugins;
  the .NET test SDKs; and nine pinned GitHub Actions, of which `setup-java`
  crossed a major to v6.

### Note on 0.1.0

`0.1.0` is published on crates.io, PyPI, npm, NuGet, Maven Central and the Go
module mirror, but it has no GitHub Release page. Its release run needed two
attempts -- NuGet had no trusted-publishing policy on the first -- and by the
second attempt Maven Central and the Go mirror both refused to repeat work they
had already done, so the job that attaches the release assets never ran. Nothing
about the published 0.1.0 artefacts is wrong; the release page is simply absent,
and 0.1.1 is the first version to carry one.

## [0.1.0] - 2026-09-10

### Added

- The `wickra-xray-core` data-driven core: `XraySpec` (JSON/TOML), `Dataset` (six
  streams — candles, trades, order-book snapshots/diffs, funding, open interest,
  liquidations), the four panel builders (footprint, order-book heatmap,
  liquidation map, funding/OI divergence), `build_frame` / `frame_at`, and the
  `Xray::command_json` JSON-over-C-ABI protocol. The parallel (rayon) and
  sequential builds are byte-for-byte identical.
- `wickra-xray` CLI: build a frame from a spec + dataset (`--stdin` / `--data`,
  `--format json` or a human-readable summary).
- Ten-language surface: native Rust, Python (PyO3), Node.js (napi) and WASM
  (wasm-bindgen), plus a C ABI hub (cbindgen) backing C, C++, C#, Go, Java and R.
- A Vue + Canvas web renderer over the WASM binding — a static, historical
  explorer that scrubs through time.
- A deterministic golden corpus (dataset, specs, byte-exact expected frames) and
  cross-language byte-equality tests across every binding.
- Test rigor: conformance, golden, `frame_at == frame`, property-based
  invariants, four cargo-fuzz targets, and the `wickra-xray-bench` criterion suite.
- Golden parity and the scrubber equality are checked from every binding,
  including the C ABI and WASM: `frame_at(t)` must equal the frame over a
  dataset that ends at `t`, which is the property the scrubbing claim rests on
  and which no full-window golden fixture can see.
- One runnable "build a frame" example per language -- including a browser
  demo for the WASM binding -- and per-language guides under `docs/`.
- A header-only C++ wrapper (`wickra_xray.hpp`) over the C ABI: the handle is
  owned, the two-call length protocol is handled, and a failed call raises.
- The R package resolves the C ABI itself: `configure` / `configure.win`
  download the matching release asset and bundle the shared library, so
  `install.packages()` works without `WKXRAY_INC` / `WKXRAY_LIB` preset.
- A release gate: every publish job waits on `gate`, which refuses to run
  unless the tagged commit's CI is green, and on `guard`, which refuses to
  publish from anything but a `v*` tag. Build provenance covers the NuGet
  package, the jar and the C ABI archives alongside the crates and wheels.
- Five static checks under `scripts/` that CI runs on every push: every binding's
  surface against the C ABI header, every version declaration against every
  other, absolute links in the binding READMEs, committed licence texts per
  published package, and the R glue against the header it compiles with.
- CI/CD: a multi-OS test matrix across ten languages, CodeQL, OpenSSF Scorecard,
  zizmor, link-check, benchmark and metadata-audit workflows, plus authored
  (tag-gated) release and web-deploy workflows.
- Repository scaffolding: Cargo workspace, supply-chain configuration
  (`deny.toml`, `osv-scanner.toml`, `lychee.toml`), lint configuration
  (`clippy.toml`), `repo-metadata.toml`, and dual `MIT OR Apache-2.0` licensing.

[Unreleased]: https://github.com/wickra-lib/wickra-xray/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-xray/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-xray/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-xray/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-xray/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-xray/compare/v0.1.8...v0.2.0
[0.1.8]: https://github.com/wickra-lib/wickra-xray/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/wickra-lib/wickra-xray/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/wickra-lib/wickra-xray/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/wickra-lib/wickra-xray/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/wickra-lib/wickra-xray/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-xray/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-xray/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-xray/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-xray/releases/tag/v0.1.0
