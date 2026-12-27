# Wickra X-Ray examples — Java

`Frame.java` builds a footprint with the [Java binding](../../bindings/java) from two
trades. Cargo makes the native library, Maven the classes:

```bash
cargo build -p wickra-xray-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Frame.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Frame
```

A Windows class path is separated by `;`. The published jar brings its library, so
`native.lib.dir` is only for this checkout.

## The examples

| Example | What it does |
|---------|--------------|
| `Frame.java` | One spec, one `load`, one `frame`. |
