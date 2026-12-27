# Wickra X-Ray — C / C++ examples

`frame.c` loads two trades and prints their footprint; all it includes is
[`wickra_xray.h`](../../bindings/c/include/wickra_xray.h). `frame.cpp` uses the class in
[`wickra_xray.hpp`](../../bindings/c/include/wickra_xray.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-xray-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/frame.c -I bindings/c/include -L target/release -lwickra_xray -lm -o frame
LD_LIBRARY_PATH=target/release ./frame        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/frame.c -I bindings/c/include target/release/wickra_xray.dll -lm -o frame.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `frame.c` | Prints a frame with one panel. |
| `frame.cpp` | The same, without a buffer to look after. |
| `scrub_test.c`, `scrub_test.cpp` | Tests: moving the cursor back and forth gives the frames of a fresh load. |
| `golden_test.c` | A test: the five frames of [`golden/`](../../golden), byte for byte. |

## Usage shape

The scrubbing tests come closest to a real chart: one `load`, one `bounds`, then a
`frame_at` for every position of the cursor.
