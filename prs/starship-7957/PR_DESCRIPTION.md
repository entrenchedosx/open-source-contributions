#### Description

Adds `unsafe_no_escape` to the `env_var` module, with the same meaning it has in `custom`: when it is set, the value is not escaped for the shell.

The module now builds its formatter in two steps. It maps `symbol` and `style` as before, then passes `env_value` through `map` or `map_no_escaping` depending on the option.

#### Motivation and Context

Closes #7957

`env_var` values are escaped for the shell, so a tcsh variable holding a prompt escape such as `%h` is printed as `%%h` and shows up literally. `custom` already has `unsafe_no_escape` for this. This adds the same opt-out to `env_var`, which needs no extra process on every prompt.

#### How Has This Been Tested?

- New unit test `unsafe_no_escape_leaves_the_value_as_it_is` in `src/modules/env_var.rs`. With `HIST=%h` and the tcsh shell, the rendered value is `%%h` by default and `%h` when the option is set.
- Ran the built binary with a tcsh prompt config and `HIST='%h'`: default gives `tsh-%%h`, with the option it gives `tsh-%h`.
- `cargo test`: 1392 passed, 8 failed. All 8 failures are the `git_status::tests::*typechange*` tests, which need file type changes that this Windows machine cannot make; they fail in the same way on `main` without this change.
- `cargo fmt`, `dprint fmt`: clean.
- Regenerated `.github/config-schema.json` with `cargo run --features config-schema -- config-schema`.

- [ ] I have tested using **MacOS**
- [ ] I have tested using **Linux**
- [x] I have tested using **Windows**

#### AI-Assistance

Have you used AI-assistance to author this PR?

- [x] Yes
- [ ] No

Scope: the implementation, the unit test, the documentation row and the schema regeneration were written with an AI coding assistant. I read the diff and ran the tests and the end-to-end check above. I can explain each part: `map_no_escaping` marks the mapped variable as verbatim instead of text, which `Painted::escaped_for` then passes through without calling `shell_prompt_escape`.

#### Checklist:

- [x] I have updated the documentation accordingly.
- [x] I have updated the tests accordingly.
- [x] I understand and have read the code I contribute and can answer questions about it.
