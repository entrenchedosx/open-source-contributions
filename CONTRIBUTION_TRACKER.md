# Open-source contribution tracker

Owner: entrenchedosx
Last updated: 2026-12-10
Published: https://github.com/entrenchedosx/open-source-contributions (public mirror of this folder)

## Status summary

| # | Repository | Stars | Opportunity | State |
|---|------------|-------|-------------|-------|
| 1 | [sharkdp/bat](https://github.com/sharkdp/bat) | 61,915 | Fix #2262: slow binary detection reads the whole file | PR [#4224](https://github.com/sharkdp/bat/pull/4224) open, 24 checks pass; a reviewer asked for a test that pins the read limit, and it was added |
| 2 | [pygments/pygments](https://github.com/pygments/pygments) | 2,228 | #3515 `application/yaml` MIME lookup; #3376 Hare binary literals | PRs [#3558](https://github.com/pygments/pygments/pull/3558) and [#3559](https://github.com/pygments/pygments/pull/3559) open |
| 3 | [sharkdp/fd](https://github.com/sharkdp/fd) | 45,489 | #1535 Unicode normalization in search patterns; #2033 exec-batch order | Skipped: #2033 already has PRs #2041 and #2061; #1535 is labelled duplicate and needs a design decision |
| 4 | [sharkdp/hyperfine](https://github.com/sharkdp/hyperfine) | 26,000 | #920 parameter-scan overflow; #1017 `--command-name` with a leading dash; #1039 Org table pipes | Skipped: every issue already has 2-3 open fix PRs |
| 5 | [Textualize/rich](https://github.com/Textualize/rich) | 58,107 | Several small correctness bugs (#4280, #4270, #4264, #4265) | Blocked: PRs are restricted to collaborators, and the AI policy needs maintainer approval first |
| 6 | [Textualize/textual](https://github.com/Textualize/textual) | 37,938 | #4968 `@on` matches a subclass; #5155 transparent component background | Blocked: AI policy needs an approved issue before a PR; #5155 already has PR #6365 |
| 7 | [sqlfluff/sqlfluff](https://github.com/sqlfluff/sqlfluff) | 22,000 | #9369 RF02 false positives for SEMI/ANTI joins | PR [#9471](https://github.com/sqlfluff/sqlfluff/pull/9471) closed: duplicate of the earlier PR #9380 |
| 8 | [starship/starship](https://github.com/starship/starship) | 49,000 | #7957 tcsh escapes `%` in `env_var` values, so `%h` cannot be used | PR [#7958](https://github.com/starship/starship/pull/7958) open |
| 9 | [honojs/hono](https://github.com/honojs/hono) | 33,497 | #5722 `parseAccept` gives `q=NaN` and `q=nan` opposite weights | Branch pushed, but this repository rejects PR creation for the account; fix and reasoning posted on the issue |
| 10 | [pallets/click](https://github.com/pallets/click) | 19,000 | #3914 `show_envvar=True` drops the `auto_envvar_prefix` name from error hints | Fix, test and changelog on branch `fix/show-envvar-auto-prefix`; 174 envvar tests pass; PR creation refused, issue locked so no comment was possible |
| 11 | [casey/just](https://github.com/casey/just) | 26,000 | #3797 two README typos | Docs fix on branch `fix/readme-typos`; PR creation refused |

Four pull requests are open: sharkdp/bat #4224, pygments #3558 and #3559, and
starship #7958. sqlfluff #9471 was closed on 2026-12-10: PR #9380 (opened on
2026-12-01) already fixes the same issue, and a maintainer pointed this out.

hono #5722 cannot become a pull request: `gh pr create` returns `entrenchedosx
does not have the correct permissions to execute CreatePullRequest`, and the
REST API returns 404 for the same request. The fork branch is pushed and the
comparison against `main` shows one commit ahead, so the restriction is on the
repository side. Another contributor reported the same error on #5719.

## Repositories examined and ranked

Ranking weighs a confirmed, unclaimed bug; local build and test ability; maintainer
responsiveness; and the chance that a focused patch is accepted.

| Rank | Repository | Field | Notes from review |
|------|------------|-------|-------------------|
| 1 | sharkdp/bat | Rust CLI / developer tool | Active (commit on review day). #2262 is labelled `help wanted`, open since 2022, and the earlier PR #2369 is closed. Root cause is small and testable. No AI restriction in CONTRIBUTING. |
| 2 | sharkdp/fd | Rust CLI / search | Active, maintainers reply in days. #1535 is a real Unicode bug but needs a design decision (normalising regex literals). #2033 is a maintainer-written ordering bug. AI use allowed with disclosure. |
| 3 | Textualize/rich | Python terminal library | Many small, well-scoped correctness bugs. But the open issues already have 2-3 claimants each, and CONTRIBUTING asks for an issue before work. Duplicate risk is high. |
| 4 | Textualize/textual | Python TUI framework | Good issue detail, but #5103 and #3449 already have claimed fixes or agents asking for approval. |
| 5 | honojs/hono | TypeScript web framework | #5701 is confirmed by two maintainers, but a contributor claimed it and the fix needs a router redesign. High duplicate risk. |
| 6 | sxyazi/yazi | Rust file manager | Clear Unicode sort bug (#4539). The AI policy requires maintainer approval in an issue before a PR, and AGENTS.md tells agents not to open PRs, so this is a poor fit for agent-prepared work. |
| 7 | tobymao/sqlglot | Python SQL engine | Many fresh, well-described parser bugs, but the project fixes them within hours. High duplicate risk. |
| 8 | pygments/pygments | Python syntax highlighter | Real issues (#3247 ReDoS, #3240 slow lexer), but fixes need deep lexer or upstream-regex work. |
| 9 | starship/starship | Rust prompt | Very active. No unclaimed, confirmed bug matched the local toolchain in this scan. |
| 10 | zellij-org/zellij | Rust terminal multiplexer | AI use allowed with disclosure, but it does not run natively on Windows, so I cannot test it on this machine. |

## Chosen contribution 1: bat #2262

- Repository: https://github.com/sharkdp/bat
- Issue: https://github.com/sharkdp/bat/issues/2262 ("Detect binary file takes too long", label `help wanted`)
- Local branch: `fix/slow-binary-detection` in `D:\contribute\bat`
- Commit: `Avoid reading whole binary input for content detection` (`7872130`)
- Patch: `portfolio/prs/bat-2262/bat-2262.patch`
- PR URL: https://github.com/sharkdp/bat/pull/4224
- Merge status: open, waiting for maintainer review (2026-12-09)
- CI: all checks pass (24 pass, 1 skipped: Winget publish). Changelog check pass.

## Chosen contribution 2: pygments #3515 → PR #3558

- Repository: https://github.com/pygments/pygments (fork `entrenchedosx/pygments`)
- Issue: https://github.com/pygments/pygments/issues/3515
- Local branch: `fix/yaml-application-mimetype`
- Commit: `YAML: recognize the registered application/yaml MIME type`
- Patch: `portfolio/prs/pygments-3515/PR_DESCRIPTION.md`
- PR: https://github.com/pygments/pygments/pull/3558
- Merge status: open, no CI checks reported yet

### Problem

`get_lexer_for_mimetype("application/yaml")` raised `ClassNotFound`, because
`YamlLexer.mimetypes` only listed `text/x-yaml`. `HttpLexer` resolves response
bodies through this lookup, so YAML responses with the RFC 9512 media type
were highlighted as plain `Text`.

### Technical changes

1. `pygments/lexers/data.py`: add `application/yaml` to `YamlLexer.mimetypes`.
2. `pygments/lexers/_mapping.py`: regenerated with `scripts/gen_mapfiles.py`.
3. `tests/test_basic_api.py`: two regression tests, one for the MIME lookup and
   one that checks `HttpLexer` gives the YAML body the same tokens as the YAML
   lexer.
4. `CHANGES`: entry under 2.22.0.

### Tests

- `python -m pytest -q --ignore=tests/contrast`: 5339 passed, 8 skipped.
- `tests/contrast` needs the missing `wcag_contrast_ratio` package.

### Concepts

- Lexer metadata (`aliases`, `filenames`, `mimetypes`) and the generated
  `_mapping.py` index.
- `HttpLexer.content_callback` delegates to `get_lexer_for_mimetype`.
- MIME suffix handling (`type/subtype+format`).

## Chosen contribution 3: pygments #3376 → PR #3559

- Repository: https://github.com/pygments/pygments
- Issue: https://github.com/pygments/pygments/issues/3376
- Local branch: `fix/hare-binary-literals`
- Commit: `Hare: recognize binary integer literals`
- PR: https://github.com/pygments/pygments/pull/3559
- Merge status: open, no CI checks reported yet

### Problem

The Hare lexer had decimal, hex and octal rules but no binary rule, so
`0b1010u8` lexed as `Number.Integer '0'` plus `Name 'b1010u8'`.

### Technical changes

1. `pygments/lexers/hare.py`: new `Number.Bin` rule before the decimal rule.
   It accepts `_` digit separators and the Hare type suffixes
   (`u`, `u8`-`u64`, `i`, `i8`-`i64`, `z`).
2. `tests/test_hare.py`: 11 regression tests cover literals, suffixes,
   separators, an adjacent operator, and the non-literal cases `0b`, `0b2`,
   `0bfoo`.
3. `CHANGES`: entry under 2.22.0.

### Tests

- `python -m pytest -q --ignore=tests/contrast`: 5348 passed, 8 skipped.

### Concepts

- `RegexLexer` rule order: the first matching rule wins, so the binary rule
  must come before the decimal rule.
- Hare integer literal suffixes and digit separators.

### Problem

`bat` inspects only the first 1024 bytes to decide whether input is binary.
After that check, `InputReader::try_new` still ran `read_until(b'\n')` on the
whole first line. A binary file with no newline, such as an OVA image, was read
into memory completely before `bat` printed `<BINARY>`. The report shows 2 m 52 s
for one OVA file.

### Technical changes

1. `src/input.rs`
   - New `read_prefix` helper reads at most `CONTENT_INSPECTION_LIMIT` (1024) bytes
     and stops after a newline, using `BufRead::fill_buf`/`consume` so no extra
     read is issued on empty input.
   - Text first lines are still completed, so shebang detection and output do not
     change.
   - A binary first line is completed lazily in `read_line` through the new
     `first_line_truncated` flag.
   - Two unit tests: a binary line is capped and replayed in full; a long text
     line is still read in full.
2. `src/controller.rs`
   - When binary output is suppressed (not piped, no `--show-nonprintable`, not
     `--binary=as-text`), print the header and footer and skip reading the body.
   - Piped output (`loop_through`) still streams every byte. This is the case the
     closed PR #2369 broke.

### Tests and benchmark

Commands and results from this machine (Windows, rustc 1.99.1):

- `cargo test --release`: 454 tests passed, 0 failed.
  - lib: 175 passed
  - integration_tests: 307 passed, 2 ignored
  - other suites: 34 passed, 3 ignored
- `cargo fmt --check`: clean.
- `cargo build --release`: finishes with one pre-existing `LiteralPath`
  dead-code warning, not touched by this change.

Benchmark: 1 GiB zero-filled file, no newline, `--decorations=always
--color=never --paging=never`, median of 3 runs:

| Binary | Median |
|--------|--------|
| Before | 1.155 s |
| After | 0.018 s |

Output checks:
- Terminal output for the 1 GiB file: identical MD5 before and after.
- Small binary with `--show-nonprintable`: identical MD5 before and after.
- Piped binary output: 1,073,741,824 bytes in both versions.

### Concepts to understand before review

- `content_inspector`: the heuristic crate bat uses; it looks at a byte prefix.
- `BufRead::fill_buf` and `consume`: read bytes that are already buffered without
  issuing a new system call.
- Lazy completion: keep a truncated prefix and finish the line only when the
  consumer needs it.
- `loop_through`: bat's `cat` mode, used when stdout is piped; it must stay lossless.
- Why the first line matters: shebang-based syntax detection reads `first_line`.

## Chosen contribution 4: sqlfluff #9369 → PR #9471

- Repository: https://github.com/sqlfluff/sqlfluff (fork `entrenchedosx/sqlfluff`)
- Issue: https://github.com/sqlfluff/sqlfluff/issues/9369
- Local branch: `fix/rf02-semi-anti-joins`
- Commit: `fix(RF02): do not count SEMI/ANTI join targets outside their clause`
- PR: https://github.com/sqlfluff/sqlfluff/pull/9471 (closed 2026-12-10)
- PR text: `portfolio/prs/sqlfluff-9369/PR_DESCRIPTION.md`

### Outcome

Maintainer `peterbud` asked why a second PR was opened, because #9380 already
fixes #9369. #9380 was opened on 2026-12-01 by `lurmou`; my duplicate search
missed it. I answered on the PR, closed #9471 in favour of #9380 and said so in
the comment. The patch is kept here as a record, not as an open contribution.

### Problem

RF02 counted the right hand table of a `LEFT SEMI` or `LEFT ANTI` join as a
table an unqualified reference could resolve to. Those joins only return rows
of the left hand side, so outside the join condition a name can only belong to
the left hand table. Every unqualified reference in the select was reported.

### Technical changes

1. `src/sqlfluff/rules/references/RF02.py`
   - New `_semi_anti_join_clauses()` maps each join target of a SEMI or ANTI
     join to its join clause, keyed by object identity, and does not enter
     nested selects.
   - A joined table is left out of the count for a reference that sits outside
     its join clause. Both sides stay in scope inside the join condition.
2. `test/fixtures/rules/std_rule_cases/RF02.yml`: four pass cases (semi and
   anti join with `ON`, semi join with `USING`, `SELECT *`) and two fail cases
   (unqualified reference in the semi join's `ON`, an inner join).

### Tests

- `pytest test/rules/yaml_test_cases_test.py -q`: 3094 passed, 6188 skipped,
  1 failed. The failure is `RF06_test_fail_unquoted_identifier_kept_apart_from_words`,
  which fails on `main` too in this environment.
- The four new pass cases fail without the change and pass with it.
- `ruff format`, `ruff check`, `mypy`: clean.

### Concepts

- `get_select_statement_info()` resolves table aliases and references for a
  select; `AliasInfo.from_expression_element` links an alias to its join target.
- `path_to()` returns an empty list when a segment is not inside another, so it
  answers "is this reference inside that join clause".
- SEMI and ANTI joins appear as `keyword` children of `join_clause` in the
  SparkSQL and Databricks dialects.

## Chosen contribution 5: starship #7957 → PR #7958

- Repository: https://github.com/starship/starship (fork `entrenchedosx/starship`)
- Issue: https://github.com/starship/starship/issues/7957
- Local branch: `feat/env-var-unsafe-no-escape`
- Commit: `feat(env_var): add unsafe_no_escape to keep prompt codes in the value`
- PR: https://github.com/starship/starship/pull/7958
- PR text: `portfolio/prs/starship-7957/PR_DESCRIPTION.md`

### Problem

`env_var` values are escaped for the shell, so a tcsh variable holding the
prompt escape `%h` prints as `%%h`. `custom` already has `unsafe_no_escape` for
this; `env_var` had no equivalent.

### Technical changes

1. `src/configs/env_var.rs`: new `unsafe_no_escape: bool` option, default `false`.
2. `src/modules/env_var.rs`: `symbol` and `style` are mapped first, then
   `env_value` goes through `map` or `map_no_escaping` depending on the option.
   `map_no_escaping` marks the segment verbatim, so `Painted::escaped_for`
   leaves it alone.
3. `docs/config/README.md`: option row. `.github/config-schema.json`
   regenerated.
4. One unit test: the value renders as `%%h` by default and `%h` with the
   option, for the tcsh shell.

### Tests

- `cargo test env_var`: 39 passed.
- `cargo test`: 1392 passed, 8 failed. The 8 are `git_status::tests::*typechange*`,
  which fail on `main` too on this Windows machine (file type changes).
- End-to-end: built binary with `STARSHIP_SHELL=tcsh` and `HIST='%h'` prints
  `tsh-%%h` by default and `tsh-%h` with the option.
- `cargo fmt` and `dprint fmt` clean.

## Chosen contribution 6: hono #5722

- Issue: https://github.com/honojs/hono/issues/5722 - `parseAccept` gives
  `q=NaN` the weight 0 and `q=nan` the weight 1.
- Checked first: no linked PR, no claim in the comments, and no maintainer
  decision. The q-parameter code had three recent merged fixes (#5349, #5357,
  #5436), so the area is maintained.
- Cause: `parseQuality` compared the raw string with `'NaN'` before falling
  back to `Number()`. The string comparison is case-sensitive, the numeric one
  is not.
- Change: removed the special case, so every weight that does not parse as a
  number returns 1, which is already the documented result for `q=invalid`.
  `handles extreme q values` is updated because `q=NaN` now sorts with the
  acceptable entries; a new test pins `NaN`, `nan`, `NAN`, `+nan` and `invalid`.
- Branch: https://github.com/entrenchedosx/hono/tree/fix/accept-unparseable-q
- PR text: `portfolio/prs/hono-5722/PR_DESCRIPTION.md`
- Tests: `bun test src/utils/accept.test.ts` passes, 33 cases, 0 failures. The
  command exits 1 only because bun cannot write `lcov.info` on this Windows
  checkout, which happens on unmodified `main` too.
- Blocked: PR creation is refused for this account on this repository. The
  change and the test output are in a comment on the issue instead.

## Pull request creation is blocked for the account (2026-12-10)

Pull requests opened on 2026-12-09 still work: bat #4224, pygments #3558 and
#3559, starship #7958. Every attempt on 2026-12-10 fails the same way in three
unrelated repositories:

| Repository | Result |
|---|---|
| honojs/hono | `GraphQL: entrenchedosx does not have the correct permissions to execute CreatePullRequest`; REST `POST /pulls` returns 404 |
| pallets/click | same two errors |
| casey/just | same two errors |

Pushes to the forks, cross-repo compare, issue comments and edits to the open
pull requests still work, so the token and the forks are fine. The open pull
request limit is not the cause: the account has four open pull requests, and the
limit applies per repository, where the count is zero.

A public GitHub issue thread reports the identical pair of errors (GraphQL
`CreatePullRequest` FORBIDDEN, REST 404) for accounts that can still push and
comment: https://github.com/NousResearch/hermes-agent/issues/131859 and
https://github.com/ScrollPrize/villa/issues/1743. The usual causes are an
anti-abuse hold on the account or an unverified primary email address.

What to do: open a compare URL for one of the branches in a browser. GitHub shows
the real reason there, for example
https://github.com/pallets/click/compare/main...entrenchedosx:click:fix/show-envvar-auto-prefix?expand=1
If no reason is shown, verify the primary email at https://github.com/settings/emails
and then ask GitHub Support to review the account.

## Next actions (owner)

1. Watch bat #4224, pygments #3558 and #3559, and starship #7958 for reviewer
   comments and CI results. Reply to any reviewer question yourself.
1a. Before any new PR, run `gh issue list -R <repo> --search 'is:issue is:open
   -linked:pr'` as well as a PR search for the issue number. The sqlfluff
   duplicate came from a PR that a comment search did not show.
1b. Issues checked on 2026-12-10 that already have a PR or a claim: bat #3845,
   #3878, #3909, #4061, #4120, #4201; fd #2256; hexyl #299; black #5828;
   nlohmann/json #6106, #6107, #6113, #6225; prettier #20590, #20591, #20608,
   #20630, #20674, #20691; pygments #3247, #3296, #3302, #3466, #3549;
   vite #23936, #24378; poetry #11326; pytest #15583; starlette #3793 (repo also
   restricts PRs to collaborators); sd #361; vulture #411; flake8 #1321
   (maintainer plans the rework himself, two closed attempts). Also open but decided by maintainers, so not taken:
   fd #2199 (breaking change), pygments #3240 (someone is prototyping),
   pytest #15402 (maintainer action plan; the PEP 562 repro passes on main).
2. Pygments reports no CI checks on the two branches yet. If a maintainer says
   CI must run, check the workflow trigger and ask for approval to run it.
3. Keep each PR to one issue. Answer reviewer questions yourself; the fd
   contribution rules say maintainer replies must not come from an AI.
4. Possible next work: ask fd maintainers about the design for #1535, or look
   at ripgrep #3635 (`-r` corrupts `-b` offsets).
