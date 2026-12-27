<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra X-Ray — a market-microstructure explorer: footprint, order-book heatmap, liquidation map, funding/OI divergence" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/ci.svg)](https://github.com/wickra-lib/wickra-xray/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-xray)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-xray)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-xray/license.svg)](https://github.com/wickra-lib/wickra-xray#license)

# Wickra X-Ray — Java

---

**A free explorer that shows, historically, what only Wickra computes — for Java. `org.wickra:wickra-xray` — prebuilt native library inside the jar, no JNI, no system dependencies.**

What a tick archive cannot show you by itself: who was the aggressor at which price, where
the resting orders stood, and where positions were liquidated. Load a stretch of it and get
those as arrays, for JavaFX, Swing or a REST answer.

## Requirements

Java 22 or later, for the FFM API in its final form. Start it with
`--enable-native-access=ALL-UNNAMED`, since the folding is native code.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-xray</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-xray:0.2.3")
```

That is all: the jar contains the native part and loads the one for your platform. With
`-Dnative.lib.dir=target/release` it takes yours, made by
`cargo build -p wickra-xray-c --release`.

## Quick start

```java
import org.wickra.xray.Xray;

String spec = """
    {"dataset_ref":"mini","symbol":"AAA",
    "panels":[{"kind":"footprint","price_bin":1.0,"bucket_ms":60000}]}""";

try (Xray xray = new Xray(spec)) {
    xray.command("""
        {"cmd":"load","dataset":{"trades":[
        {"ts":1000,"price":100.4,"qty":2.0,"side":"buy"}]}}""");
    System.out.println(xray.command("{\"cmd\":\"frame\"}"));
}
System.out.println(Xray.version());
```

### API

`{"cmd":"frame_at","ts":…}` is `frame` as it would have been at that millisecond. An
`IllegalArgumentException` from the constructor is about the spec; whatever is wrong with a
command stands in its answer, beside `"ok":false`. The seven commands are listed in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

Roughly 0.3 µs per trade for a footprint, whatever the length. `command` has the core fold
two times for each string it returns
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-xray/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://xray.wickra.org/api/java>
- **Example:** [`examples/java/Frame.java`](https://github.com/wickra-lib/wickra-xray/blob/main/examples/java/Frame.java)
- **Specs for each panel:** [Cookbook.md](https://github.com/wickra-lib/wickra-xray/blob/main/docs/Cookbook.md)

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
