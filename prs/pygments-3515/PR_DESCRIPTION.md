# YAML: recognize the registered `application/yaml` MIME type

Fixes #3515.

## Problem

`get_lexer_for_mimetype("application/yaml")` raises `ClassNotFound`, because
`YamlLexer.mimetypes` only lists the legacy `text/x-yaml` type. `HttpLexer`
looks up the response body lexer by MIME type, so a YAML response served with
the media type registered in RFC 9512 is highlighted as plain `Text`.

```python
from pygments.lexers import HttpLexer

response = "HTTP/1.1 200 OK\nContent-Type: application/yaml\n\nanswer: 42\n"
list(HttpLexer().get_tokens(response))[-1]  # before: (Token.Text, 'answer: 42\n')
```

## Change

- Add `application/yaml` next to `text/x-yaml` in `YamlLexer.mimetypes`.
- Regenerate `pygments/lexers/_mapping.py` with `scripts/gen_mapfiles.py`.
- Add two regression tests in `tests/test_basic_api.py`:
  - the MIME lookup returns `YamlLexer`;
  - `HttpLexer` highlights an `application/yaml` body with the same tokens as
    the YAML lexer.
- Add a `CHANGES` entry.

## Tests

- `python -m pytest -q --ignore=tests/contrast` → 5339 passed, 8 skipped.
- `tests/contrast` was not run: it needs the `wcag_contrast_ratio` package,
  which is missing in this environment. Nothing in this change touches styles.

## AI disclosure

I used an AI coding agent to investigate and draft this change. I reviewed the
diff, ran the tests above, and can explain each part of it.
