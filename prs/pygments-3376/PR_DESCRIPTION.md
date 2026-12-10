# Hare: recognize binary integer literals

Fixes #3376.

## Problem

The Hare lexer has rules for decimal, hexadecimal and octal literals, but none
for binary literals. A valid literal is split into a decimal zero and an
identifier:

```python
from pygments.lexers.hare import HareLexer

list(HareLexer().get_tokens_unprocessed("0b1010u8"))
# [(0, Token.Literal.Number.Integer, '0'), (1, Token.Name, 'b1010u8')]
```

## Change

- Add a binary number rule before the decimal rule, so `0b` literals are one
  `Number.Bin` token.
- The rule accepts digit separators (`0b1010_1010`) and the Hare integer type
  suffixes (`u`, `u8`/`u16`/`u32`/`u64`, `i`/`i8`/.../`i64`, `z`), which keeps
  the suffix in the same token.
- `0b2`, `0bfoo` and a bare `0b` are not binary literals; they still lex as the
  decimal zero and an identifier, as before.
- Add `tests/test_hare.py` with regression tests for literals, suffixes,
  separators, an adjacent operator and the non-literal cases.
- Add a `CHANGES` entry.

## Tests

- `python -m pytest -q --ignore=tests/contrast` → 5348 passed, 8 skipped.
- `tests/contrast` was not run: it needs the `wcag_contrast_ratio` package,
  which is missing in this environment. Nothing in this change touches styles.

## AI disclosure

I used an AI coding agent to investigate and draft this change. I reviewed the
diff, ran the tests above, and can explain each part of it.
