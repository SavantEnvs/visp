# array2d-load: known upstream crashes

Reproducers for bugs in ViSP's matrix readers (`modules/core/include/visp3/core/vpArray2D.h`) that
the `array2d-load` harness reaches on purpose. They are not seeds: this directory is not in the
Mayhemfile's `testsuite:`, so a run never starts from them. Byte 0 of each file picks the reader
(`data[0] % 6`: 0/1 text `load`, 2/3 binary `load`, 4/5 `loadYAML`; odd = with the header buffer).

Replay one with the standalone reproducer from the image:

    /mayhem/build/harnesses/fuzz_array2d_load-standalone mayhem/array2d-load/known-crashes/<file>

| file | reader | result |
|---|---|---|
| `yaml-col-overflow.yml` | `loadYAML` | ASan heap-buffer-overflow WRITE at `vpArray2D.h:929`: a data row with more values than `cols:` writes past the row (`A[i][j++]` is never bounded by `cols`). |
| `yaml-row-overflow.yml` | `loadYAML` | ASan heap-buffer-overflow READ in `vpArray2D::operator[]` (`vpArray2D.h:696`, from `:929`): more data rows than `rows:` index past `rowPtrs`. |
| `binary-empty-oom.bin` | binary `load` | Out-of-memory (libFuzzer `malloc(...)` limit / `-rss_limit_mb`, ~6 GB in 3 allocations, `vpArray2D.h:833-835`): the 1-byte input `0x08` is an empty binary file. The header loop `while (c != '\0') { file.read(&c, 1); h += c; }` has no EOF check and a failed read leaves `c` unchanged, so `h` grows without bound. This is the input Mayhem's startup probe died on. |
| `binary-header-no-nul.bin` | binary `load` | The same unbounded header growth (out-of-memory, `vpArray2D.h:833-835`) for any binary file with no NUL byte. |

The harness skips these inputs (they are outside the format `vpArray2D::save(binary=true)` writes:
a NUL-terminated header, then `rows` and `cols`), so the standalone reproducer exits 0 on them; the
crash shows when the same file body (without byte 0) is given to `vpArray2D<double>::load(path, A,
true)` directly.

Not kept as files because the outcome depends on stack contents, not on the input (the harness
skips them too, since the reader allocates from uninitialized dimensions):

- Binary `load` on a file that ends inside the `cols` field (or `rows`): `file.read` leaves the
  rest of the `unsigned int` uninitialized and `resize(rows, cols)` allocates from it
  (`vpArray2D.h:476/491`), with no size check on `rows`/`cols`.
- Text `load` when the stream fails before `>> rows` or `>> cols` (a `# ` comment line of
  `FILENAME_MAX` bytes or more, a file of comments only, or a file that ends after `rows`):
  `rows`/`cols` are used uninitialized.
- Any reader given a header that declares a matrix larger than the file (`resize()` has no size
  check), e.g. text `4000000000 4000000000`: an out-of-memory before any element is read.
