# decimen-codec

A Decimen-specific build of [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp):
QR-only, reader-only, plus a **tracked decode path** the stock library cannot
offer — the receiver's whole reason to fork.

## Why this exists

Decimen's receiver decodes the *same* codes at the *same* positions dozens of
times per second. Stock zxing re-runs detection — finder pattern search,
transform estimation — on every single frame, and detection is the expensive
half of a decode. This fork adds `readTracked`: rebuild the module→pixel
homography from the previous decode's position quad, binarize, sample the
grid, Reed–Solomon decode. No detection at all.

Measured (Node, synthetic captures at 3 px/module, `bench/bench.mjs`):

| input | stock full | tracked | speedup |
|---|---|---|---|
| V27 clean | 2.6 ms | 1.8 ms | 1.5× |
| V40 clean | 8.2 ms | 3.1 ms | 2.6× |
| V40 blurred | 7.4 ms | 3.7 ms | 2.0× |

Byte-for-byte parity with the stock path on every tested input. The binary is
a fraction of the size of upstream zxing-wasm's (all non-QR formats compiled
out).

Drift tolerance: the cached quad may be off by ~1 px (at 3 px/module) before
tracked decode fails. The receiver refreshes the quad on every successful
decode and falls back to `readFull` (which re-anchors) on any failure, so
tracked is purely opportunistic — it can be slower under motion, never wrong.

## API (embind, ES6 module)

- `readFull(ptr, width, height, tryHarder, maxSymbols, returnErrors)` →
  `vector<DecimenResult>` — stock acquisition, QR-only, invert/rotate sweeps
  hard-off. Error results carry positions (crop-seeding sightings).
- `readTracked(ptr, width, height, dim, x0,y0, x1,y1, x2,y2, x3,y3)` →
  `DecimenResult` — the fast path. Quad = a previous result's `position`
  (topLeft, topRight, bottomRight, bottomLeft), `dim` = module count.
- `DecimenResult`: `{ valid, error, bytes: Uint8Array, position }`.
- Debug helpers: `trackedMatrix`, `projectPoint`, `binarizedRow`.

Buffers are RGBA in wasm heap memory (`_malloc` + `HEAPU8.set`). Internally
the wrapper extracts a luminance plane before binarizing — HybridBinarizer
fed raw RGBA silently misreads the buffer (ReadBarcode.cpp does the same
extraction; see `toLum` in the wrapper).

## Building

```
./build.sh              # → dist/ (bootstraps the pinned emsdk on first run)
node bench/bench.mjs    # verify — parity and drift lines are the gate
```

The emscripten toolchain is pinned in `build.sh` (`EMSDK_VERSION`) — same
source + same toolchain reproduces the same binary. Bump it deliberately and
re-run the bench.

`third_party/zxing-cpp` is a git submodule pinned to an upstream commit —
clone with `--recurse-submodules`, or run `git submodule update --init` after
a plain clone. Upstream updates: check out a newer commit in the submodule,
rebuild, re-run the bench — parity and drift lines are the regression gate.

## License

[AGPL-3.0-or-later](LICENSE). Incorporates
[zxing-cpp](https://github.com/zxing-cpp/zxing-cpp) under the Apache License
2.0 (`third_party/zxing-cpp/LICENSE`, an unmodified pinned submodule); see
[NOTICE](NOTICE).

For commercial licensing outside the AGPL, open an issue or contact the
author.
