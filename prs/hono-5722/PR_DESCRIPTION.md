# fix(accept): treat every unparseable q value the same way

Fixes #5722.

## Problem

`parseQuality` special-cases the exact string `'NaN'` before it falls back to
`Number()`. Because that comparison is case-sensitive, the same malformed weight
gets opposite meanings:

```ts
parseAccept('text/html;q=NaN')[0].q // 0
parseAccept('text/html;q=nan')[0].q // 1
```

`Number()` returns `NaN` for `nan`, `NAN` and `+nan` too, so they hit the generic
branch and become `1`. Two spellings of the same malformed value therefore sort
in opposite directions.

## Change

Remove the case-sensitive special case and let the `Number.isNaN()` fallback
handle every unparseable weight. That fallback already returns `1`, which is the
documented behaviour for other malformed values such as `q=invalid` (see
`preserves original q string in params`). The rule is now one sentence: if the
weight does not parse as a number, the entry is treated as fully acceptable.

This keeps the handling of valid values, out-of-range values (`q=2`, `q=-1`,
`q=Infinity`) and empty weights unchanged.

## Tests

- `treats every unparseable q value the same way` checks `NaN`, `nan`, `NAN`,
  `+nan` and `invalid`, and that `q=NaN` and `q=nan` produce the same weight.
- `handles extreme q values` is updated: `q=NaN` now sorts with the acceptable
  entries instead of the rejected ones.

`bun test src/utils/accept.test.ts` passes. There is no `(fail)` line; the
command exits 1 only because bun cannot write its coverage file on this Windows
checkout (`EINVAL ... Failed to write lcov.info`), which also happens on
untouched main.

## AI disclosure

I used an AI coding agent (Freebuff) to find and prepare this change. I read the
diff, ran the tests above, and can explain each part.
