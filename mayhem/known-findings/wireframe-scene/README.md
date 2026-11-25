# wireframe-scene: known upstream bug (target dropped)

The `wireframe-scene` target fuzzed `vpWireFrameSimulator::initScene(const char *)`, which parses
wireframe-simulator scene files (`.bnd`) with the old C lexer/parser in
`modules/robot/src/wireframe-simulator` (`vpLex.cpp`, `vpParser.cpp`, `vpBoundio.cpp`). It is no
longer a Mayhem target: one byte is enough to crash the parser, so Mayhem's startup check on the
target passed or failed by chance (runs #6 and #8 failed, #5 and #7 passed), and no harness filter
on the input bytes is allowed. The harness is kept here, unbuilt, as `fuzz_wireframe_scene.cpp`.

## Reproducer

`signed-char-0xF9.bnd` is the 1-byte file `0xF9` (Base64 `+Q==`). It was Mayhem's probe input in
run #8, and ASan reported a heap-buffer-overflow on it straight away.

| file | result |
|---|---|
| `signed-char-0xF9.bnd` | ASan out-of-bounds read in `lex()` at `vpLex.cpp:272`: `chtbl[static_cast<int>(CURC)]`, where `CURC` is a (signed) `char`. Any byte >= 0x80 gives a negative index, which reads up to 128 bytes before the table. |

## Root causes

1. **Signed-char table lookups.** `lex()`/`lexecho()` index `chtbl` and `scantbl` with a signed
   `char`, at `vpLex.cpp:272` and at every other `CURC` lookup (`:302`, `:304`, `:331`, `:340`,
   `:346`, `:389`, `:398`, and the `is*t()` macros at `:105-111`). Any byte >= 0x80 in a `.bnd` file
   reads out of bounds. The "use after free" reports Mayhem gave are the same negative index landing
   in a freed chunk.
2. **Integer overflow.** `lex()` accumulates integer literals in an `int`
   (`myint = myint * 10 + digit`, `vpLex.cpp:341`): a signed overflow (UBSan) on any run of 10 or
   more digits, e.g. `1234567890123`.

## Replay

Add `fuzz_wireframe_scene` back to `HARNESSES` in `mayhem/harnesses/CMakeLists.txt` (with the
source copied next to it), rebuild, then run:

    /mayhem/build/harnesses/fuzz_wireframe_scene-standalone mayhem/known-findings/wireframe-scene/signed-char-0xF9.bnd
