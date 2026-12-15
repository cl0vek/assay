# assay

A testing toolkit for Cave: assertions that explain a failure, table-driven
rows, golden files, property tests with generators and shrinking, and
micro-benchmarks. One module, `assay`, with no dependency on other quarries.

`cave test` runs every `fn test_NAME() -> bool` and reports only `ok` or
`FAILED (returned false)`, plus whatever the test printed. A test written as
`return a == 3 && b == 4` therefore says nothing about which half failed or
what the values were. assay keeps a record of each assertion and prints, when
something fails, what was expected, what was found and where they differ.

## Why it exists

The test files of thirteen existing quarries (agate, basalt, chert, flint,
gneiss, mica, obsidian, ochre, pumice, seam, shale, slate, strata; about
3,000 tests) were read before this one was designed. The same helpers are
written again in nearly every file:

| Hand-written helper (names as found) | Found in | assay replacement |
|---|---|---|
| bytes against `&str`, printing got/want: `is_text`, `same_text`, `expect`, `same`, `is_bytes`, `check_bytes` | nearly every file (165 uses of `std::bytes_eq_str`, 86 of `std::bytes_eq`, 349 `print(` calls) | `eq_str`, `eq_bytes`, `eq_text` |
| `expect_i32`, `check(ok, label)` | most files | `eq_i32`, `eq_i64`, `check` |
| `opt_i32`, `opt_i64`, `none_i32`, `none_i64`, `some_is`, `is_none`, `some_text`, `none_text`, `is_f64`, `no_f64` | agate, flint, slate, shale and others | `some_i32`, `some_i64`, `some_f64`, `some_str`, `none_i32`, `none_i64`, `is_some`, `is_none` |
| `kind(e) -> i32`, `kind_code`, `fails(r, want)`, because enums have no `==` | agate, mica, flint, slate | `is_err`, `ok_i32`, `ok_i64`, `ok_str`, and `eq_bytes` on the error's message |
| `close(a, b, tol)`, `under` | flint, strata | `near_f64`, `close_f64` |
| hand-rolled generators: `rng_next` (SplitMix64), `next_random`, `next` | chert, gneiss, obsidian, strata | `Rng`, and the `gen_*` generators |
| `row(...)` returning a failure count, with a `report(...)` printer | obsidian | `row`, `next_row`, the `rows:` summary |
| an escape printer `show` | ochre | `escape`, used by every byte-string failure |
| timing with `net::monotonic_millis` | obsidian | `bench_begin`, `bench_running`, `bench_report` |
| `&&` chains of twenty calls, which stop at the first false | every file | assertions that record and carry on |

## Depending on it

In a `quarry.manifest`, with the path to this package's `src` directory:

```
dep:assay=../assay/src
```

Tests are run by the compiler directly, so pass the same thing on the
command line:

```
cave test tests/yours_test.cave --dep yours=src --dep assay=../assay/src
```

A program (a benchmark, say) is built with `quarry build`, or with
`cave build main.cave --dep assay=../assay/src -o main`.

## Guide

Every block below is a complete file. Each was compiled and run with the
command shown, and the output under it is the real output.

### A first test

Start a `Check` with `begin`, pass it to each assertion, and return `end`.
Every assertion takes a last argument saying what is being checked; it also
returns whether it held, which can be ignored.

```cave
use assay::Check

fn slug(title: &str) -> bytes {
    var out: bytes = seq_new()
    for i in 0..len(title) {
        let c = title[i]
        if c == ' ' {
            push(out, '-')
        } else if c >= 'A' && c <= 'Z' {
            push(out, c + 32)
        } else {
            push(out, c)
        }
    }
    return out
}

fn test_slug() -> bool {
    var t = assay::begin("slug")
    assay::eq_str(&mut t, &slug("Hello World"), "hello-world", "two words")
    assay::eq_str(&mut t, &slug("Tabs\tstay"), "tabs-stay", "a tab")
    let short = slug("a b c")
    assay::eq_i32(&mut t, len(short), 5, "length")
    return assay::end(&t)
}
```

```
$ cave test slug_test.cave --dep assay=../assay/src
test test_slug ... FAILED (returned false)
  --- test_slug stdout ---
  assay: slug: FAILED (1 of 3 checks failed)
    1) a tab: bytes differ at offset 4: got 9 bytes, want 9 bytes
         got:  "tabs\tstay"
         want: "tabs-stay"
                    ^
test result: 0 passed; 1 failed
```

The third assertion still ran. Bytes are shown escaped (`\t`, `\n`, `\xNN`
for anything that is not printable ASCII), and a long string is cut to a
window around the first difference. A passing test prints nothing.

Two rules of the language shape how tests are written:

- `len(f(x))` is rejected (E0315); bind the result first, as `short` above.
- `f(&mut t, t.rows)` is rejected (E0403), and so is a nested
  `assay::prop_result(&mut p, assay::gen_i64(&mut p, 0, 9) < 5)` (E0401).
  Bind the inner value with `let` first.

### Tables

Call `row` (or `row_str`, `row_label`) before the assertions of each row.
All rows run; the report tags each failure with its row and counts the rows
that failed. `next_row` numbers the rows itself, for a helper called once per
row (see `examples/agate_base64_test.cave`).

```cave
use std::Option
use assay::Check

fn test_parse_table() -> bool {
    var inputs: [str] = seq_new()
    var wants: [i64] = seq_new()
    push(inputs, "0")
    push(wants, 0)
    push(inputs, "-17")
    push(wants, -17)
    push(inputs, "+5")
    push(wants, 5)
    push(inputs, "1e3")
    push(wants, 1000)
    var t = assay::begin("parse_i64_decimal")
    for i in 0..len(inputs) {
        assay::row_str(&mut t, i as i64, &inputs[i])
        let text = std::bytes_from_str(&inputs[i])
        assay::some_i64(&mut t, std::parse_i64_decimal(&text), wants[i], "parsed")
    }
    return assay::end(&t)
}
```

```
  assay: parse_i64_decimal: FAILED (2 of 4 checks failed)
    1) [row 2: +5] parsed: expected Some(5), got None
    2) [row 3: 1e3] parsed: expected Some(1000), got None
    rows: 2 of 4 failed
```

Only the first 5 failures are described in full (`set_limit` changes that);
the rest are counted: `... 12 more failures not shown (limit 5)`.

### Sections, notes and multi-line text

`section` names a part of a test. `note` and its variants remember context
that is printed only if something fails: under the next failure, or, when
no failure follows them, at the end of a failing report. A new row or
section discards the unused notes of the previous one.

When both sides of a byte-string comparison span several lines, the report
adds a line diff.

```cave
use assay::Check

fn render(width: i32) -> bytes {
    var out: bytes = seq_new()
    std::append_str(&mut out, "name   qty\n")
    std::append_str(&mut out, "apple    3\n")
    if width > 10 {
        std::append_str(&mut out, "pear    12\n")
    }
    std::append_str(&mut out, "total   15\n")
    return out
}

fn test_render() -> bool {
    var t = assay::begin("render")
    assay::section(&mut t, "narrow")
    assay::note_i64(&mut t, "width", 10)
    assay::eq_str(&mut t, &render(10), "name   qty\napple    3\npear    12\ntotal   15\n", "table")
    assay::section(&mut t, "wide")
    assay::note_i64(&mut t, "width", 20)
    assay::eq_str(&mut t, &render(20), "name   qty\napple    3\npear    12\ntotal   15\n", "table")
    return assay::end(&t)
}
```

```
  assay: render: FAILED (1 of 2 checks failed)
    1) [narrow] table: bytes differ at offset 22 (line 3, column 1): got 33 bytes, want 44 bytes
         got:  "name   qty\napple    3\ntotal   15\n"
         want: "name   qty\napple    3\npear    12\ntotal   15\n"
                                        ^
         line diff (- want, + got):
         @@ want line 1, got line 1 @@
           name   qty
           apple    3
         - pear    12
           total   15
         note: width = 10
    notes:
         note: width = 20
```

The diff is also available on its own:

```cave
fn main() -> i32 {
    var out: bytes = seq_new()
    let want = std::bytes_from_str("one\ntwo\nthree\nfour\n")
    let got = std::bytes_from_str("one\n2\nthree\nfour\nfive\n")
    let changed = assay::diff_lines(&want, &got, &mut out)
    print(changed)
    let wrote = fs::write_all(1, &out)
    return 0
}
```

```
3
@@ want line 1, got line 1 @@
  one
- two
+ 2
  three
  four
+ five
```

### Enums and errors

Cave has no `==` for enums, so an error value cannot be compared directly.
`is_err` and `is_ok` accept a `Result` of any types; `ok_i32`, `ok_i64`,
`ok_bool` and `ok_str` check the `Ok` value. To check which error came back,
format it with the library's own message function and compare the text, as
`x64` in `examples/agate_base64_test.cave` does:

```
    1) [row 1: Zm 9v] error: bytes differ at offset 23: got 24 bytes, want 24 bytes
         got:  "invalid byte at offset 2"
         want: "invalid byte at offset 3"
                                       ^
```

`is_some<T>`, `is_none<T>`, `is_ok<T, E>` and `is_err<T, E>` take their
argument by value, so a `Result` holding an owned buffer is consumed by the
check.

### Golden files

`golden` compares output with a file. A missing file is a failure, never a
silent creation.

```cave
use assay::Check

fn report() -> bytes {
    var out: bytes = seq_new()
    std::append_str(&mut out, "items: 3\ntotal: 15\n")
    return out
}

fn test_report_matches_golden_file() -> bool {
    var t = assay::begin("report")
    assay::golden(&mut t, "report.golden.txt", &report(), "report text")
    return assay::end(&t)
}
```

```
$ cave test report_test.cave --dep assay=../assay/src
  assay: report: FAILED (1 of 1 check failed)
    1) report text: golden file report.golden.txt cannot be read (errno 2); run with ASSAY_UPDATE=1 to create it
$ ASSAY_UPDATE=1 cave test report_test.cave --dep assay=../assay/src
test test_report_matches_golden_file ... ok
$ cave test report_test.cave --dep assay=../assay/src
test test_report_matches_golden_file ... ok
```

After the file was edited by hand to say `total: 16`:

```
  assay: report: FAILED (1 of 1 check failed)
    1) report text: golden file report.golden.txt differs: bytes differ at offset 17 (line 2, column 9): got 19 bytes, want 19 bytes
         got:  "items: 3\ntotal: 15\n"
         want: "items: 3\ntotal: 16\n"
                                  ^
         line diff (- want, + got):
         @@ want line 1, got line 1 @@
           items: 3
         - total: 16
         + total: 15
         (run with ASSAY_UPDATE=1 to accept the new output)
```

The path is used as given, so it is relative to the directory `cave test` is
run from. Update mode writes `PATH.assay-tmp` and renames it over the file;
the directory must exist. `ASSAY_UPDATE` is read from `/proc/self/environ`
(Cave has no environment API), so update mode works on Linux only; use
`golden_with(..., update, ...)` to decide some other way.

### Property tests

A property test runs a loop body many times with generated values and, when
a run fails, searches for a smaller failing case. Cave has no closures, so
the loop is written out: `prop_next` starts each run, the `gen_*` functions
produce values, and `prop_result` (or `prop_check`) reports the run.

This property is deliberately false:

```cave
use assay::Prop

// Deliberately wrong for some inputs: the sum of a list is "never" above 100.
fn test_sum_is_small() -> bool {
    var p = assay::prop_begin("sum is small", 200)
    while assay::prop_next(&mut p) {
        let xs = assay::gen_i64s(&mut p, 0, 1000, 20)
        var sum: i64 = 0
        for x in xs {
            sum = sum + x
        }
        assay::prop_result(&mut p, sum <= 100)
    }
    return assay::prop_end(&p)
}
```

```
  assay: sum is small: FAILED (case 9 of 200 falsified the property, seed 20141106)
    shrunk from 3 draws to 3 in 65 replays
    minimal failing case:
      i64s in [0, 1000] (len 1): [101]
    reproduce with ASSAY_SEED=20141106
```

The reported case is the smallest one: a single element, exactly one above
the bound. The seed is `default_seed()` unless the environment variable
`ASSAY_SEED` holds an integer (`ASSAY_SEED=99 cave test ...` found the same
minimal case from a different first failure) or the test calls `prop_seed`.
Runs are deterministic for a given seed.

Assertions can be used inside the loop with a `Check` per run; the report
of the minimal case then includes the assertion report:

```cave
use assay::Prop
use assay::Check

fn reverse(v: &[i64]) -> [i64] {
    var out: [i64] = seq_new()
    var i = len(v)
    while i > 0 {
        i = i - 1
        push(out, v[i])
    }
    return out
}

fn test_reverse_twice_is_identity() -> bool {
    var p = assay::prop_begin("reverse twice", 300)
    while assay::prop_next(&mut p) {
        let xs = assay::gen_i64s(&mut p, -100, 100, 50)
        let name = assay::gen_ascii(&mut p, 8)
        var t = assay::begin("case")
        let once = reverse(&xs)
        let twice = reverse(&once)
        assay::eq_i64s(&mut t, &twice, &xs, "reversed twice")
        assay::eq_i32(&mut t, len(once), len(xs), "same length")
        assay::le_i32(&mut t, len(name), 8, "name length")
        assay::prop_check(&mut p, &t)
    }
    return assay::prop_end(&p)
}
```

How it works: every generator draws unsigned numbers from a recorded stream.
To shrink, assay re-runs the loop body on edited copies of the stream of the
failing run (pieces deleted, numbers made smaller) and keeps a copy when the
body still fails and the stream is shorter or smaller. Generators map smaller
draws to simpler values (zero, the bound nearest zero, shorter collections),
so no generator needs its own shrinker, and generators of your own built from
these (see `gen_more`) shrink too. Consequences:

- The loop body runs again during shrinking (up to 2000 times by default;
  `prop_shrink_limit`), then once more to describe the minimal case. It must
  not depend on anything but the generated values. `prop_replaying` tells a
  body that it is not running a fresh case.
- The body must call `prop_result` or `prop_check` once per run; a run that
  does neither counts as passed.
- The result is a local minimum. The tests check that the classic cases
  reach the true minimum (see "Running the tests").
- Sizes grow from 0 at the first case to `prop_max_size` (default 64) at
  the last; collection lengths average about half the size.

### Code that must trap

A trap (an index out of range, a failed conversion) ends the process, so it
can only be observed from another process. `fork_child` runs a block in a
forked child, and `child_stops` or `child_completes` asserts how it ended.

```cave
use assay::Check

fn third(v: &[i64]) -> i64 {
    return v[2]
}

fn test_third_traps_on_a_short_list() -> bool {
    var t = assay::begin("third")
    var v: [i64] = seq_new()
    push(v, 1)
    if assay::fork_child(&mut t) {
        // Only the child runs this block.
        print(third(&v))
        assay::child_exit(&t)
    }
    assay::child_stops(&mut t, "index 2 of a one-element list")
    return assay::end(&t)
}
```

Only two outcomes can be told apart: the child reached `child_exit`, or it
did not. `proc::wait_any` gives no exit status, so "exited with status 3"
and "died with signal 11" cannot be asserted. The trap message of the child
goes to the standard error of the test. Assertions the child made before
`child_exit` are carried to the parent's report.

### Benchmarks

`bench_running` is the loop condition. It first grows the batch size until a
batch takes the sample time, then times that many iterations per sample.

```cave
use assay::Bench

fn main() -> i32 {
    var data: bytes = seq_new()
    for i in 0..4096 {
        push(data, (i % 251) as u8)
    }
    var bn = assay::bench_begin("sum 4096 bytes")
    assay::bench_bytes(&mut bn, 4096)
    while assay::bench_running(&mut bn) {
        var sum: i64 = 0
        for c in data {
            sum = sum + (c as i64)
        }
        assay::bench_keep(&mut bn, sum)
    }
    var out: bytes = seq_new()
    assay::bench_report(&bn, &mut out)
    let wrote = fs::write_all(1, &out)
    return 0
}
```

```
$ cave build sum.cave --dep assay=../assay/src -o sum && ./sum
bench sum 4096 bytes: 35.60 us/iter (median of 10 samples x 2753 iterations)
  min 33.78 us, mean 36.36 us, stddev 2.53 us (7.0%)
  throughput: 115.06 MB/s
  checksum: 16569983843400
```

Notes on measuring:

- The only clock Cave offers is `net::monotonic_millis`, with millisecond
  resolution. Each sample therefore runs for at least 100 ms by default
  (`bench_config`), which bounds the clock error at about 1% per sample, and
  a default run takes a little over a second. Work that takes longer than
  the sample time runs once per sample.
- A debug build is not optimised. Use `cave build --release` for numbers
  that mean anything; the example above is a debug build.
- An optimising build removes work whose result is unused. This was checked
  with `--release` on a loop of 100 xorshift rounds: with the result
  discarded the benchmark reported 0.43 ns per iteration, the same as an
  empty loop (0.42 ns); with the result passed to `bench_keep` it reported
  349 ns. Pass a result of the work to `bench_keep` or `bench_keep_bytes`.
- `bench_opaque` returns its argument computed from run-time values, for an
  input that is a literal in the source. In the experiments made for this
  package it never changed a measurement (the compiler either folded the
  whole computation with or without it, or did not fold it at all), so
  treat it as a precaution, not as a verified barrier.
- The `checksum` line shows that results were used. Its value depends on
  the number of iterations run, so it differs between runs, and it can be 0
  (repeated equal results cancel at some counts).
- `bench_compare` prints the ratio of two medians and warns when the
  difference is smaller than the spread of the samples plus the clock
  resolution.

`examples/bench` measures `std::sort_i64` at five sizes. A `--release` build
printed, among other lines:

```
bench sort_i64 shuffled n=1000: 26.39 us/iter (median of 7 samples x 2463 iterations)
  min 24.77 us, mean 26.16 us, stddev 772.38 ns (3.0%)
  throughput: 37.89M items/s
compare ordered 10000 with shuffled 10000: 1.40x faster (783.13 us against 1.10 ms per iteration)
compare shuffled 10000 again with shuffled 10000: 1.02x faster (1.08 ms against 1.10 ms per iteration)
  warning: the difference is within the measurement noise (about 12.6%)
```

## Before and after

`examples/agate_base64_test.cave` and `examples/mica_parse_test.cave` are
slices of the test files of two other quarries (agate's base64 tests, mica's
strict-parsing tests) rewritten with assay. The originals are not modified.
Run them from this directory:

```
cave test examples/agate_base64_test.cave --dep assay=src --dep agate=../agate/src
cave test examples/mica_parse_test.cave --dep assay=src --dep mica=../mica/src
```

One test of agate, before:

```cave
fn e64(variant: Base64, text: &str, want: &str) -> bool {
    let src = std::bytes_from_str(text)
    var out: bytes = seq_new()
    agate::base64_encode(variant, &src, &mut out)
    if !std::bytes_eq_str(&out, want) {
        print(&out)
        return false
    }
    return true
}

fn test_base64_rfc4648_vectors_encode() -> bool {
    return e64(Base64::Standard, "", "") &&
        e64(Base64::Standard, "f", "Zg==") &&
        e64(Base64::Standard, "fo", "Zm8=") &&
        e64(Base64::Standard, "foo", "Zm9v") &&
        e64(Base64::Standard, "foob", "Zm9vYg==") &&
        e64(Base64::Standard, "fooba", "Zm9vYmE=") &&
        e64(Base64::Standard, "foobar", "Zm9vYmFy")
}
```

and after:

```cave
fn e64(t: &mut Check, variant: Base64, text: &str, want: &str) {
    assay::next_row(t, text)
    let src = std::bytes_from_str(text)
    var out: bytes = seq_new()
    agate::base64_encode(variant, &src, &mut out)
    assay::eq_str(t, &out, want, "encoded")
}

fn test_base64_rfc4648_vectors_encode() -> bool {
    var t = assay::begin("RFC 4648 encode")
    e64(&mut t, Base64::Standard, "", "")
    e64(&mut t, Base64::Standard, "f", "Zg==")
    e64(&mut t, Base64::Standard, "fo", "Zm8=")
    e64(&mut t, Base64::Standard, "foo", "Zm9v")
    e64(&mut t, Base64::Standard, "foob", "Zm9vYg==")
    e64(&mut t, Base64::Standard, "fooba", "Zm9vYmE=")
    e64(&mut t, Base64::Standard, "foobar", "Zm9vYmFy")
    return assay::end(&t)
}
```

With the expectation for `"foob"` changed to `"Zm9vYg="` in a copy of each
file, the original printed:

```
test test_base64_rfc4648_vectors_encode ... FAILED (returned false)
  --- test_base64_rfc4648_vectors_encode stdout ---
  Zm9vYg==
```

and the assay version printed:

```
test test_base64_rfc4648_vectors_encode ... FAILED (returned false)
  --- test_base64_rfc4648_vectors_encode stdout ---
  assay: RFC 4648 encode: FAILED (1 of 7 checks failed)
    1) [row 4: foob] encoded: want is a prefix of got: got 8 bytes, want 7 bytes
         got:  "Zm9vYg=="
         want: "Zm9vYg="
                       ^
    rows: 1 of 7 failed
```

The same exercise on mica (two versions of the SemVer precedence chain
swapped in a copy) gave, from the assay version:

```
  assay: precedence: FAILED (6 of 257 checks failed)
    1) [row 37: 1.0.0-beta.11 against 1.0.0-beta.2] compare: i32 values differ
         got:  1
         want: -1
         diff: +2 (got - want)
    2) [row 37: 1.0.0-beta.11 against 1.0.0-beta.2] compare_total: i32 values differ
         got:  1
         want: -1
         diff: +2 (got - want)
    3) [row 37: 1.0.0-beta.11 against 1.0.0-beta.2] lt: bool values differ
         got:  false
         want: true
```

followed by two more failures, a count of the one not shown, and
`rows: 2 of 64 failed, first 5 failures shown`. Not every original helper
was poor: mica's `bad` already printed
`got: leading zero at offset 9; wanted: leading zero at offset 8` and the
input. What the rewrite removed there is the code: `kind_code`,
`same_error`, `fails`, `is_text` and `shows` are gone from the slice.

## API

Every assertion counts itself in the `Check`, returns whether it held, and
takes `what`, a short description of the thing checked, as its last
argument. The fields of `Check`, `Prop` and `Bench` are internal state; the
fields of `BenchStats` and `Rng` are meant to be read.

### Text and environment

| Item | What it does |
|---|---|
| `fn escape(text: &[u8], out: &mut bytes)` | Append `text` with everything a terminal would hide or mangle made visible. |
| `fn env_get(name: &str, out: &mut bytes) -> bool` | Copy the value of the environment variable `name` into `out` (replacing its contents) and return `true`, or return `false` and leave `out` empty when it is not set. |
| `fn env_flag(name: &str) -> bool` | Whether the environment variable `name` is switched on: set, not empty and not `0`. |

### The record of a test

| Item | What it does |
|---|---|
| `struct Check` | The record of one test: how many assertions ran, how many failed, and the rendered description of the first failures. |
| `fn begin(name: &str) -> Check` | Start the record of a test called `name` (any text; it heads the report). |
| `fn set_limit(t: &mut Check, n: i32)` | Set how many failures are described in full (default 5; a value below 1 is taken as 1). |
| `fn ok(t: &Check) -> bool` | Whether every assertion so far held. |
| `fn failures(t: &Check) -> i64` | The number of assertions that have failed so far. |
| `fn report_to(t: &Check, out: &mut bytes)` | Append the report of the test to `out`. |
| `fn end(t: &Check) -> bool` | Finish the test: return whether every assertion held, and when one did not, write the report (`report_to`) to standard output, where `cave test` shows it. |

### Sections, rows and notes

| Item | What it does |
|---|---|
| `fn section(t: &mut Check, name: &str)` | Name the part of the test that follows; failures there are tagged `[name]`. |
| `fn row(t: &mut Check, index: i64)` | Start row `index` of a table-driven test: failures until the next `row` are tagged `[row INDEX]`, and the report ends with how many rows failed. |
| `fn row_label(t: &mut Check, index: i64, label: &[u8])` | `row` with a label (the row's input, usually) shown beside the index, escaped and cut to 48 bytes. |
| `fn row_str(t: &mut Check, index: i64, label: &str)` | `row_label` for a `str` label. |
| `fn next_row(t: &mut Check, label: &str)` | Start the next row, numbered from 0 by the count of rows started so far, with a `str` label. |
| `fn next_row_bytes(t: &mut Check, label: &[u8])` | `next_row` for a label in bytes. |
| `fn rows_end(t: &mut Check)` | Leave the current row: later failures carry no row tag. |
| `fn note(t: &mut Check, text: &str)` | Remember a line of context. |
| `fn note_i64(t: &mut Check, label: &str, value: i64)` | `note` with an integer value: `note: LABEL = VALUE`. |
| `fn note_f64(t: &mut Check, label: &str, value: f64)` | `note` with a float value, printed as `print` would. |
| `fn note_bytes(t: &mut Check, label: &str, value: &[u8])` | `note` with a byte-string value, quoted, escaped and cut to 200 bytes. |

### Plain conditions

| Item | What it does |
|---|---|
| `fn check(t: &mut Check, cond: bool, what: &str) -> bool` | Assert that `cond` is true. |
| `fn is_false(t: &mut Check, cond: bool, what: &str) -> bool` | Assert that `cond` is false. |
| `fn fail(t: &mut Check, message: &str) -> bool` | Record a failure with the message `message`, for a path the test should not reach. |
| `fn fail_bytes(t: &mut Check, what: &str, detail_text: &[u8]) -> bool` | `fail` with a computed detail: the report line is `what: "DETAIL"`, the detail escaped and cut to 200 bytes. |
| `fn eq_bool(t: &mut Check, got: bool, want: bool, what: &str) -> bool` | Assert that two booleans are equal. |

### Integers

| Item | What it does |
|---|---|
| `fn eq_i64(t: &mut Check, got: i64, want: i64, what: &str) -> bool` | Assert `got == want` for `i64`. |
| `fn ne_i64(t: &mut Check, got: i64, unwanted: i64, what: &str) -> bool` | Assert `got != unwanted` for `i64`. |
| `fn lt_i64(t: &mut Check, got: i64, bound: i64, what: &str) -> bool` | Assert `got < bound` for `i64`. |
| `fn le_i64(t: &mut Check, got: i64, bound: i64, what: &str) -> bool` | Assert `got <= bound` for `i64`. |
| `fn gt_i64(t: &mut Check, got: i64, bound: i64, what: &str) -> bool` | Assert `got > bound` for `i64`. |
| `fn ge_i64(t: &mut Check, got: i64, bound: i64, what: &str) -> bool` | Assert `got >= bound` for `i64`. |
| `fn in_range_i64(t: &mut Check, got: i64, low: i64, high: i64, what: &str) -> bool` | Assert `low <= got && got <= high` for `i64` (both ends included). |
| `fn eq_i32(t: &mut Check, got: i32, want: i32, what: &str) -> bool` | Assert `got == want` for `i32`; see `eq_i64`. |
| `fn ne_i32(t: &mut Check, got: i32, unwanted: i32, what: &str) -> bool` | Assert `got != unwanted` for `i32`. |
| `fn lt_i32(t: &mut Check, got: i32, bound: i32, what: &str) -> bool` | Assert `got < bound` for `i32`. |
| `fn le_i32(t: &mut Check, got: i32, bound: i32, what: &str) -> bool` | Assert `got <= bound` for `i32`. |
| `fn gt_i32(t: &mut Check, got: i32, bound: i32, what: &str) -> bool` | Assert `got > bound` for `i32`. |
| `fn ge_i32(t: &mut Check, got: i32, bound: i32, what: &str) -> bool` | Assert `got >= bound` for `i32`. |
| `fn in_range_i32(t: &mut Check, got: i32, low: i32, high: i32, what: &str) -> bool` | Assert `low <= got && got <= high` for `i32` (both ends included). |
| `fn eq_u8(t: &mut Check, got: u8, want: u8, what: &str) -> bool` | Assert that two bytes are equal. |

### Floats

| Item | What it does |
|---|---|
| `fn eq_f64(t: &mut Check, got: f64, want: f64, what: &str) -> bool` | Assert that two `f64` are equal with no tolerance: `got == want`, or both NaN. |
| `fn near_f64(t: &mut Check, got: f64, want: f64, tolerance: f64, what: &str) -> bool` | Assert `\|got - want\| <= tolerance` (an absolute tolerance). |
| `fn close_f64(t: &mut Check, got: f64, want: f64, relative: f64, absolute: f64, what: &str) -> bool` | Assert that two `f64` agree to a relative tolerance with an absolute floor: `\|got - want\| <= max(absolute, relative * max(\|got\|, \|want\|))`. |
| `fn lt_f64(t: &mut Check, got: f64, bound: f64, what: &str) -> bool` | Assert `got < bound` for `f64`. |
| `fn le_f64(t: &mut Check, got: f64, bound: f64, what: &str) -> bool` | Assert `got <= bound` for `f64`. |
| `fn gt_f64(t: &mut Check, got: f64, bound: f64, what: &str) -> bool` | Assert `got > bound` for `f64`. |
| `fn ge_f64(t: &mut Check, got: f64, bound: f64, what: &str) -> bool` | Assert `got >= bound` for `f64`. |
| `fn in_range_f64(t: &mut Check, got: f64, low: f64, high: f64, what: &str) -> bool` | Assert `low <= got && got <= high` for `f64`. |

### Byte strings

| Item | What it does |
|---|---|
| `fn diff_lines(want: &[u8], got: &[u8], out: &mut bytes) -> i32` | Append a line-by-line diff of `want` and `got` to `out` and return the number of lines that differ (deleted plus inserted; 0, with nothing appended, when the texts are equal). |
| `fn eq_bytes(t: &mut Check, got: &[u8], want: &[u8], what: &str) -> bool` | Assert that two byte strings are equal. |
| `fn eq_str(t: &mut Check, got: &[u8], want: &str, what: &str) -> bool` | `eq_bytes` with the expected value as text: the usual way to check output a test built in a buffer. |
| `fn eq_text(t: &mut Check, got: &str, want: &str, what: &str) -> bool` | `eq_bytes` for two `str` values. |
| `fn ne_bytes(t: &mut Check, got: &[u8], unwanted: &[u8], what: &str) -> bool` | Assert that two byte strings differ. |
| `fn is_empty(t: &mut Check, got: &[u8], what: &str) -> bool` | Assert that a byte string is empty. |
| `fn contains(t: &mut Check, text: &[u8], part: &[u8], what: &str) -> bool` | Assert that `text` contains `part` somewhere (an empty `part` always is). |
| `fn contains_str(t: &mut Check, text: &[u8], part: &str, what: &str) -> bool` | `contains` with the part as text. |
| `fn lacks_str(t: &mut Check, text: &[u8], part: &str, what: &str) -> bool` | Assert that `text` does not contain `part`. |
| `fn starts_with(t: &mut Check, text: &[u8], prefix: &[u8], what: &str) -> bool` | Assert that `text` begins with `prefix`. |
| `fn starts_with_str(t: &mut Check, text: &[u8], prefix: &str, what: &str) -> bool` | `starts_with` with the prefix as text. |
| `fn ends_with(t: &mut Check, text: &[u8], suffix: &[u8], what: &str) -> bool` | Assert that `text` ends with `suffix`. |
| `fn ends_with_str(t: &mut Check, text: &[u8], suffix: &str, what: &str) -> bool` | `ends_with` with the suffix as text. |

### Sequences

| Item | What it does |
|---|---|
| `fn eq_i64s(t: &mut Check, got: &[i64], want: &[i64], what: &str) -> bool` | Assert that two sequences of `i64` are equal. |
| `fn eq_i32s(t: &mut Check, got: &[i32], want: &[i32], what: &str) -> bool` | Assert that two sequences of `i32` are equal; see `eq_i64s`. |
| `fn eq_bytes_seq(t: &mut Check, got: &[bytes], want: &[bytes], what: &str) -> bool` | Assert that two sequences of byte strings are equal. |
| `fn eq_str_seq(t: &mut Check, got: &[bytes], want: &[str], what: &str) -> bool` | `eq_bytes_seq` with the expected elements as a sequence of `str`. |

### Option and Result

| Item | What it does |
|---|---|
| `fn is_some<T>(t: &mut Check, got: Option<T>, what: &str) -> bool` | Assert that an `Option` of any type is `Some`. |
| `fn is_none<T>(t: &mut Check, got: Option<T>, what: &str) -> bool` | Assert that an `Option` of any type is `None`. |
| `fn some_i64(t: &mut Check, got: Option<i64>, want: i64, what: &str) -> bool` | Assert that `got` is `Some(want)` for `Option<i64>`. |
| `fn some_i32(t: &mut Check, got: Option<i32>, want: i32, what: &str) -> bool` | Assert that `got` is `Some(want)` for `Option<i32>`. |
| `fn some_bool(t: &mut Check, got: Option<bool>, want: bool, what: &str) -> bool` | Assert that `got` is `Some(want)` for `Option<bool>`. |
| `fn some_f64(t: &mut Check, got: Option<f64>, want: f64, what: &str) -> bool` | Assert that `got` is `Some(want)` for `Option<f64>`, compared as by `eq_f64` (no tolerance; a NaN matches a NaN). |
| `fn some_str(t: &mut Check, got: Option<bytes>, want: &str, what: &str) -> bool` | Assert that `got` is `Some` of bytes equal to the text `want`, compared as by `eq_str`. |
| `fn none_i64(t: &mut Check, got: Option<i64>, what: &str) -> bool` | Assert that an `Option<i64>` is `None`; a failure shows the value it held. |
| `fn none_i32(t: &mut Check, got: Option<i32>, what: &str) -> bool` | Assert that an `Option<i32>` is `None`; a failure shows the value it held. |
| `fn is_ok<T, E>(t: &mut Check, got: Result<T, E>, what: &str) -> bool` | Assert that a `Result` of any types is `Ok`. |
| `fn is_err<T, E>(t: &mut Check, got: Result<T, E>, what: &str) -> bool` | Assert that a `Result` of any types is `Err`. |
| `fn ok_i64<E>(t: &mut Check, got: Result<i64, E>, want: i64, what: &str) -> bool` | Assert that `got` is `Ok(want)` for a `Result<i64, E>` with any error type. |
| `fn ok_i32<E>(t: &mut Check, got: Result<i32, E>, want: i32, what: &str) -> bool` | Assert that `got` is `Ok(want)` for a `Result<i32, E>` with any error type. |
| `fn ok_bool<E>(t: &mut Check, got: Result<bool, E>, want: bool, what: &str) -> bool` | Assert that `got` is `Ok(want)` for a `Result<bool, E>` with any error type. |
| `fn ok_str<E>(t: &mut Check, got: Result<bytes, E>, want: &str, what: &str) -> bool` | Assert that `got` is `Ok` of bytes equal to the text `want`, for a `Result<bytes, E>` with any error type. |

### Golden files

| Item | What it does |
|---|---|
| `fn golden_with(t: &mut Check, path: &str, actual: &[u8], update: bool, what: &str) -> bool` | Assert that `actual` equals the contents of the golden file at `path`, or, when `update` is true, make the file hold `actual`. |
| `fn golden(t: &mut Check, path: &str, actual: &[u8], what: &str) -> bool` | `golden_with`, updating when the environment variable `ASSAY_UPDATE` is switched on (set, not empty, not `0`): `ASSAY_UPDATE=1 cave test ...` rewrites every golden file the tests compare against. |

### Work in a child process

| Item | What it does |
|---|---|
| `fn fork_child(t: &mut Check) -> bool` | Fork the test process to run some work in a child, for asserting that the work stops the program (a trap such as an out-of-range index or a failed conversion) or that it does not. |
| `fn child_exit(t: &Check)` | End a child started by `fork_child`: record that it got here and whether its own assertions held (their report travels to the parent), then exit the process at once. |
| `fn child_stops(t: &mut Check, what: &str) -> bool` | Wait for the child started by `fork_child` and assert that it stopped before reaching `child_exit`: it trapped, exited or was killed. |
| `fn child_completes(t: &mut Check, what: &str) -> bool` | Wait for the child started by `fork_child` and assert that it reached `child_exit` with all of its own assertions holding. |

### Random numbers

| Item | What it does |
|---|---|
| `struct Rng` | A small deterministic random number generator: SplitMix64 (Steele, Lea and Flood, "Fast splittable pseudorandom number generators", 2014; the constants are those of Vigna's public-domain `splitmix64.c`). |
| `fn rng(seed: i64) -> Rng` | A generator seeded with `seed`. |
| `fn rng_next(r: &mut Rng) -> i64` | The next 64 random bits, as an `i64` (so half of the results are negative). |
| `fn rng_below(r: &mut Rng, n: i64) -> i64` | A uniform number in `0..n` (without modulo bias). |
| `fn rng_range(r: &mut Rng, low: i64, high: i64) -> i64` | A uniform number in `low..=high`, any two `i64` bounds (the full range included); reversed bounds are swapped. |
| `fn rng_f64(r: &mut Rng) -> f64` | A uniform `f64` in `[0, 1)`: 53 random bits times 2^-53. |

### Property tests

| Item | What it does |
|---|---|
| `struct Prop` | The state of one property test: the generator, the case counter, the recorded choices of the current case, and the shrinker. |
| `fn default_seed() -> i64` | The seed property tests use when `ASSAY_SEED` is not set and `prop_seed` is not called. |
| `fn prop_begin(name: &str, cases: i32) -> Prop` | Start a property test called `name` that tries `cases` generated cases (below 1 is taken as 1). |
| `fn prop_seed(p: &mut Prop, seed: i64)` | Pin the seed, ignoring `ASSAY_SEED`: for a test that depends on the exact cases. |
| `fn prop_max_size(p: &mut Prop, size: i32)` | Set the largest size (default 64; below 0 is taken as 0). |
| `fn prop_shrink_limit(p: &mut Prop, replays: i32)` | Set how many times the loop body may be re-run to shrink a failing case (default 2000; 0 turns shrinking off). |
| `fn prop_next(p: &mut Prop) -> bool` | Move to the next run of the loop body and return whether there is one. |
| `fn prop_result(p: &mut Prop, passed: bool)` | Report the current run: `passed` false means the property does not hold for the generated values. |
| `fn prop_check(p: &mut Prop, t: &Check)` | `prop_result` from a `Check` used inside the loop body: the run passes when `ok(t)`. |
| `fn prop_failed(p: &Prop) -> bool` | Whether a case has failed (so far). |
| `fn prop_replaying(p: &Prop) -> bool` | Whether the current run replays recorded choices (a shrink candidate or the final showing of the minimal case) and is not a fresh case. |
| `fn gen_size(p: &Prop) -> i32` | The current size: 0 at the first case, growing to the largest size at the last. |
| `fn prop_report_to(p: &Prop, out: &mut bytes)` | Append the report of the property test to `out`. |
| `fn prop_end(p: &Prop) -> bool` | Finish the property test: return whether every case passed, and when one did not, write the report (`prop_report_to`) to standard output. |
| `fn prop_note_i64(p: &mut Prop, label: &str, value: i64)` | Add a line `LABEL = VALUE` to the description of the minimal failing case. |
| `fn prop_note_bytes(p: &mut Prop, label: &str, value: &[u8])` | `prop_note_i64` for a byte-string value, quoted, escaped and cut to 200 bytes. |

### Generators: integers

| Item | What it does |
|---|---|
| `fn gen_i64(p: &mut Prop, low: i64, high: i64) -> i64` | An `i64` in `low..=high` (reversed bounds are swapped; the full range is allowed), biased toward the values that break code: of every 16 results about 3 are edge values (the bounds and their neighbours, the value nearest zero, 1 and -1, powers of two and their neighbours), 2 lie within a few steps of zero, 3 have a random bit width and 8 are uniform. |
| `fn gen_i32(p: &mut Prop, low: i32, high: i32) -> i32` | `gen_i64` for `i32`: an edge-biased `i32` in `low..=high`. |
| `fn gen_uniform_i64(p: &mut Prop, low: i64, high: i64) -> i64` | An `i64` in `low..=high` with every value equally likely (no edge bias). |
| `fn gen_index(p: &mut Prop, n: i32) -> i32` | A uniform index in `0..n`, for choosing one of `n` alternatives. |
| `fn gen_bool(p: &mut Prop) -> bool` | A fair coin. |
| `fn gen_weighted(p: &mut Prop, weights: &[i64]) -> i32` | An index into `weights` chosen with probability proportional to its weight. |

### Generators: floats

| Item | What it does |
|---|---|
| `fn gen_f64(p: &mut Prop) -> f64` | Any `f64`: about one in four is a special value (0, 1, -1, 0.5, -0.0, the machine epsilon, the smallest subnormal and normal numbers, the largest finite number and its negative, both infinities, NaN), the rest are an edge-biased integer up to 2^53 in magnitude times a power of two from 2^-64 to 2^64, whole numbers being common. |
| `fn gen_f64_finite(p: &mut Prop) -> f64` | `gen_f64` without the infinities and NaN: always a finite `f64` (a product too large for one becomes the largest finite number with its sign). |
| `fn gen_f64_range(p: &mut Prop, low: f64, high: f64) -> f64` | An `f64` in `low..=high` for finite bounds: usually uniform (one of 2^53 evenly spaced points), and about one time in eight exactly `low` or `high`. |

### Generators: collections

| Item | What it does |
|---|---|
| `fn gen_more(p: &mut Prop, count: i32, max_len: i32) -> bool` | Whether to add another element to a collection that has `count` so far and may have at most `max_len`: the building block of every collection generator, for collections of your own types: `while assay::gen_more(&mut p, len(xs), 20) { push(xs, make(&mut p)) }`. |
| `fn gen_i64s(p: &mut Prop, low: i64, high: i64, max_len: i32) -> [i64]` | A sequence of up to `max_len` edge-biased `i64` in `low..=high` (as `gen_i64`), its length scaled by the size (see `gen_more`). |
| `fn gen_i32s(p: &mut Prop, low: i32, high: i32, max_len: i32) -> [i32]` | `gen_i64s` for `i32`. |
| `fn gen_permutation(p: &mut Prop, n: i32) -> [i32]` | A uniformly random permutation of `0..n` (Fisher-Yates; empty for `n` below 1). |
| `fn gen_bytes(p: &mut Prop, max_len: i32) -> bytes` | A byte string of up to `max_len` arbitrary bytes, its length scaled by the size. |
| `fn gen_from(p: &mut Prop, alphabet: &[u8], max_len: i32) -> bytes` | A byte string of up to `max_len` bytes drawn uniformly from `alphabet` (empty when the alphabet is). |
| `fn gen_ascii(p: &mut Prop, max_len: i32) -> bytes` | A string of up to `max_len` printable ASCII characters (32 to 126), uniform. |
| `fn gen_utf8(p: &mut Prop, max_chars: i32) -> bytes` | Valid UTF-8 text of up to `max_chars` code points of mixed encoded width: half are ASCII (all 128, control characters and NUL included), the rest are spread over the 2-, 3- and 4-byte ranges with extra weight on their first and last code points and the neighbours of the surrogate gap; surrogates never appear. |

### Benchmarks

| Item | What it does |
|---|---|
| `struct Bench` | The state of one benchmark: the calibration, the samples taken (milliseconds per batch of `iters` iterations) and a checksum that keeps measured work alive. |
| `struct BenchStats` | What a benchmark measured, per iteration, in nanoseconds: the fastest sample, the median, the mean and the sample standard deviation (0 with fewer than two samples), over `samples` samples of `iters` iterations each. |
| `fn bench_begin(name: &str) -> Bench` | Start a benchmark called `name`. |
| `fn bench_config(b: &mut Bench, samples: i32, sample_ms: i32)` | Set the number of samples (at least 1) and the least duration of one sample in milliseconds (at least 1). |
| `fn bench_items(b: &mut Bench, n: i64)` | Declare that one iteration processes `n` items; the report then gives items per second. |
| `fn bench_bytes(b: &mut Bench, n: i64)` | Declare that one iteration processes `n` bytes; the report then gives bytes per second. |
| `fn bench_running(b: &mut Bench) -> bool` | The loop condition of a benchmark: `while assay::bench_running(&mut b) { ...work... }`. |
| `fn bench_keep(b: &mut Bench, value: i64)` | Fold a result of the measured work into the benchmark's checksum, so that an optimising build (`--release`) cannot discard the work as unused. |
| `fn bench_keep_bytes(b: &mut Bench, value: &[u8])` | `bench_keep` for a buffer the work produced: folds in its length and its first, middle and last bytes. |
| `fn bench_opaque(b: &Bench, value: i64) -> i64` | Return `value` unchanged, but computed from a run-time zero and the loop counter so that the optimiser has no constant to fold or hoist out of the loop, for an input that would otherwise be a compile-time constant: `let n = assay::bench_opaque(&b, 1000)`. |
| `fn bench_checksum(b: &Bench) -> i64` | The checksum accumulated by `bench_keep` (0 if it was never called). |
| `fn bench_from_samples(name: &str, iters: i64, sample_ms: &[i64]) -> Bench` | A finished benchmark made from recorded figures: `sample_ms[i]` is the duration in milliseconds of sample `i`, each of `iters` iterations (below 1 is taken as 1). |
| `fn bench_stats(b: &Bench) -> BenchStats` | The statistics of the samples taken so far; see `BenchStats`. |
| `fn bench_report(b: &Bench, out: &mut bytes)` | Append the report of a benchmark to `out`: the median time per iteration with the sample and iteration counts, then the fastest sample, mean and standard deviation (also as a percentage of the mean), then the throughput at the median for a declared size (`bench_items`, `bench_bytes`, written like `1.61M items/s` and `40.96 MB/s`; prefixes are decimal, so 1 MB is 10^6 bytes), then the checksum when `bench_keep` was used. |
| `fn bench_compare(base: &Bench, new: &Bench, out: &mut bytes) -> f64` | Compare two finished benchmarks: append a line saying how many times slower or faster `new` is than `base` (by median time per iteration) and return that ratio, `new / base`. |

## Error handling

assay's functions do not return errors; a problem is a failed assertion
with a description, or a documented fallback:

- No function traps on any argument: empty inputs, reversed or equal
  bounds, the full `i64` range, counts below 1, NaN bounds and empty weight
  lists all have defined results, given in each function's documentation
  comment.
- `golden`: an unreadable file, or a failed write in update mode, fails the
  assertion and names the errno.
- `fork_child`: a failed fork, or a second fork while a child is pending,
  makes the following `child_stops` or `child_completes` fail with the
  reason. Calling those without `fork_child` fails with
  `no child process: call fork_child first, once per assertion`.
- `env_get` returns `false` when `/proc/self/environ` cannot be read, so
  `ASSAY_SEED` and `ASSAY_UPDATE` are then treated as not set. An
  `ASSAY_SEED` that is not a decimal `i64` is ignored.
- `gen_weighted` returns -1 when no weight is positive.
- A property-test run that reads more than 1,000,000 draws gets zeros from
  then on, which ends every collection.
- `bench_stats` and `bench_report` on a benchmark with no samples give
  zeros and `no samples`; `bench_compare` returns 0.0 and says it cannot
  compare.

## Limits

- Linux only for `ASSAY_SEED`, `ASSAY_UPDATE` (`/proc/self/environ`) and
  for `fork_child` (`proc::fork`). The rest has no platform dependency
  beyond the standard library.
- The clock has millisecond resolution; see "Benchmarks". There is no way
  to count allocations or instructions.
- A child's exit status or signal cannot be observed; see "Code that must
  trap". A child that never finishes is not timed out by assay; the 60
  second limit of `cave test` ends the test.
- There are no assertions on enum values, since a generic function cannot
  compare or print them. Compare their text form.
- Typed helpers exist for `i64`, `i32`, `u8`, `bool`, `f64` and byte
  strings, and sequences of `i64`, `i32` and byte strings. There are none
  for `i16`, `u16`, `u32`, `f32` or maps; convert with `as` or compare a
  formatted form.
- Shrinking finds a local minimum within a budget of replays. It is not
  guaranteed to find the smallest case for every property.
- The line diff is minimal while the texts differ in at most 1000 lines and
  lines times differences is at most twenty million; beyond that the whole
  differing middle is shown as replaced, and the first line says so. At
  most 200 diff lines are printed, each cut to 120 bytes.
- A report describes at most `limit` failures (default 5) and keeps about
  4 kB of unused notes.
- Generated floats do not cover every bit pattern with equal probability:
  they are an integer of up to 53 bits times a power of two, plus a table
  of special values.
- A `Check` is not shared between tests: `cave test` runs each test in its
  own process.

## Running the tests

From this directory:

```
cave test tests/assay_test.cave --dep assay=src
```

There are 293 tests. They write scratch files named
`assay-test-PID-NAME` under `$TMPDIR` if it is set and otherwise under the
directory returned by `scratch()` at the top of the test file (`/tmp`), and
remove them. The tests of failure reports compare whole reports byte for
byte through `report_to` and `prop_report_to`.

Checks made beyond the test file, with scripts that are not part of the
package:

- `Rng` against an independent Python implementation of SplitMix64: 15,000
  values (`rng_next`, `rng_below`, `rng_range` and `rng_f64` for six seeds)
  compared, 0 differences. The first outputs for seeds 0 and 1234567 are
  also asserted in the test file.
- `diff_lines` against a Python longest-common-subsequence computation: for
  600 random pairs of texts (464 of them different), the number of changed
  lines equals lines(want) + lines(got) - 2 * LCS in every case.
- 19 hand-made mutations of `src/assay.cave` (a wrong constant in the
  generator, a swapped comparison in the shrinker, an off-by-one in the
  first-difference search, a golden file created silently, and so on) were
  each run against the tests; every one made at least one test fail.
- The shrinker tests assert exact minimal cases, among them: a list whose
  sum exceeds a bound shrinks to one element just over the bound; "contains
  a value of at least 1000" shrinks to `[1000]`; `x >= 50` in
  `-1000..=1000` shrinks to 50; a float above 1.5 shrinks to 2.0.
