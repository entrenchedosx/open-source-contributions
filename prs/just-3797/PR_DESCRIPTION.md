## Problem

Two typos in `README.md`, as reported in #3797:

- `each occurance of the flag` — misspelled.
- `You can also default to listing recipes this behavior by settting the
  environment variable ...` — `default to listing recipes this behavior` and
  `settting` are garbled.

## Change

- `occurance` → `occurrence`.
- `You can also default to listing recipes this behavior by settting the
  environment variable ...` → `You can also enable this behavior by setting the
  environment variable ...`, matching the spelling used elsewhere in the readme.

Documentation only. No code or behaviour changes.

Closes #3797.

Branch: https://github.com/entrenchedosx/just/tree/fix/readme-typos
