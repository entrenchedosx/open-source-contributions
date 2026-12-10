An option with `show_envvar=True` shows the environment variable on the help page, including one derived from `auto_envvar_prefix`. The error hint does not, so the same option gives two different messages.

**Problem**

```python
@click.command(context_settings={"auto_envvar_prefix": "MYAPP"})
@click.option("--port", type=int, required=True, show_envvar=True)
def cli(port): ...
```

```
$ cli --help
  --port INTEGER  [env var: MYAPP_PORT; required]

$ cli
Error: Missing option '--port'.
```

With `envvar="MYAPP_PORT"` the error reads `Missing option '--port' (env var: 'MYAPP_PORT').`

**Cause**

`Option.get_error_hint` only reads `self.envvar`. The derivation from `ctx.auto_envvar_prefix` lives in `Option.get_help_extra`, so the help page knows the name and the error hint does not.

**Change**

- New `Option._get_envvar_names(ctx)` returns the explicit `envvar` values, or the name derived from `auto_envvar_prefix` when the option reads the prefix. It returns an empty tuple when there is nothing to show, and accepts `ctx=None` because `get_error_hint` allows it.
- `get_help_extra` and `get_error_hint` both use the helper, so the help page and the error messages name the same variable.
- `CHANGES.md` entry under 9.0.0.
- `.. versionchanged:: 9.0` in the `get_error_hint` docstring.

Behaviour with an explicit `envvar`, with a sequence, with an empty `envvar`, and with `allow_from_autoenv=False` is unchanged.

**Tests**

`tests/test_options.py::test_missing_envvar_auto_prefix` covers the missing option and the invalid value, with `auto_envvar_prefix` set:

```
Error: Missing option '--port' (env var: 'TEST_PORT').
Error: Invalid value for '--port' (env var: 'TEST_PORT'): 'x' is not a valid integer.
```

The test fails on `main` (`Error: Missing option '--port'.`) and passes with the change.

- `python -m pytest -q`: 2605 passed, 102 skipped, 31000 deselected, 1 xfailed
- `python -m pytest tests/test_options.py -q -k "envvar"`: 174 passed (re-run by the parent agent)
- `ruff check`, `ruff format --check`, `mypy src/click/core.py`: clean

fixes #3914

Branch: https://github.com/entrenchedosx/click/tree/fix/show-envvar-auto-prefix
