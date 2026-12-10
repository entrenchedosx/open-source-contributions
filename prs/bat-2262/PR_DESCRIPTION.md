# Avoid reading whole binary input for content detection

Fixes #2262.

## Problem

`bat` inspects the first 1024 bytes to classify input. After that, it still read
the complete first line into memory. A binary file with no newline was therefore
read in full before bat printed `<BINARY>`. The issue reports 2 m 52 s for an OVA
file; the closed PR #2369 started a fix but broke piped binary output.

## Root cause

`InputReader::try_new` called `read_until(b'\n')` without a limit. The inspection
limit existed, but it did not limit the read. The printer then walked every binary
line even when `print_line` discarded it.

## Change

- Cap the first-line pre-read at the existing 1024-byte inspection limit.
  Text lines are still completed, so shebang detection and normal output do
  not change.
- For binary input, keep the truncated prefix and finish the line lazily in
  `read_line`, only if something asks for the content.
- Skip the body entirely when binary output is suppressed: not piped, no
  `--show-nonprintable`, and not `--binary=as-text`.
- Piped output (`loop_through`) still streams all bytes unchanged. This is
  deliberate, but it means `bat file > out` still reads the whole file, so a
  measurement taken that way shows no difference; run bat on a terminal (a pty)
  to see the change.
- Add a `CHANGELOG.md` bugfix entry.

## Reproduction

```sh
# ~1 GiB of zeros, no newline
dd if=/dev/zero of=big.bin bs=1M count=1024
time bat --decorations=always --color=never --paging=never big.bin
```

## Benchmark

Windows, release build, median of 3 runs, same file:

| Before | After |
|--------|-------|
| 1.155 s | 0.018 s |

## Tests

- `cargo test --release`: 454 passed, 0 failed.
- New unit tests:
  - `binary_first_line_is_read_lazily`
  - `binary_first_line_is_not_read_past_the_inspection_limit` - a `BufRead`
    test double asserts on the read offset itself, so removing the 1024-byte
    cap fails the test instead of passing silently.
  - `long_text_first_line_is_still_read_in_full`
- `cargo fmt --check` is clean.
- Verified byte-identical terminal output, `--show-nonprintable` output, and
  piped byte count against the previous build.

## AI disclosure

I used an AI coding agent (Freebuff) to help investigate and draft this change.
I ran the tests and benchmark above on my machine, reviewed the diff, and can
explain each part of it.
