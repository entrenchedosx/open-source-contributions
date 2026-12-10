# Open-source contributions

Work by [entrenchedosx](https://github.com/entrenchedosx) on real bugs in large,
active projects (1,000+ stars). Each change has a reproduction, a fix, tests,
and a pull request against the upstream repository.

## Open pull requests

| Project | Issue | Pull request | What it changes |
|---|---|---|---|
| sharkdp/bat | [#2262](https://github.com/sharkdp/bat/issues/2262) | [#4224](https://github.com/sharkdp/bat/pull/4224) | Binary detection no longer reads the whole first line. A 1 GiB newline-free file goes from 1.155 s to 0.018 s. |
| pygments/pygments | [#3515](https://github.com/pygments/pygments/issues/3515) | [#3558](https://github.com/pygments/pygments/pull/3558) | The YAML lexer recognizes the registered `application/yaml` media type. |
| pygments/pygments | [#3376](https://github.com/pygments/pygments/issues/3376) | [#3559](https://github.com/pygments/pygments/pull/3559) | The Hare lexer recognizes binary integer literals such as `0b1010u8`. |
| starship/starship | [#7957](https://github.com/starship/starship/issues/7957) | [#7958](https://github.com/starship/starship/pull/7958) | New `env_var.unsafe_no_escape` option keeps shell prompt codes such as `%h`. |

## Closed

| Project | Pull request | Why |
|---|---|---|
| sqlfluff/sqlfluff | [#9471](https://github.com/sqlfluff/sqlfluff/pull/9471) | Closed as a duplicate: PR #9380 already fixed the same issue. |

## Branches without a pull request

GitHub refused pull request creation for the account on 2026-12-10 in three
repositories (`GraphQL: ... does not have the correct permissions to execute
CreatePullRequest`, REST 404). Pushes, comments and compare still work. These
changes are complete and tested, and wait for a pull request:

| Project | Issue | Branch | Status |
|---|---|---|---|
| pallets/click | [#3914](https://github.com/pallets/click/issues/3914) | [`fix/show-envvar-auto-prefix`](https://github.com/entrenchedosx/click/tree/fix/show-envvar-auto-prefix) | Error hints name the `auto_envvar_prefix` variable. 174 envvar tests pass. |
| casey/just | [#3797](https://github.com/casey/just/issues/3797) | [`fix/readme-typos`](https://github.com/entrenchedosx/just/tree/fix/readme-typos) | Two README typos. |
| honojs/hono | [#5722](https://github.com/honojs/hono/issues/5722) | [`fix/accept-unparseable-q`](https://github.com/entrenchedosx/hono/tree/fix/accept-unparseable-q) | Every unparseable `q` value gets weight 1. 33 tests pass. |

## Files

- [`CONTRIBUTION_TRACKER.md`](CONTRIBUTION_TRACKER.md) — full record: ranking of
  the reviewed projects, each contribution, test output and next actions.
- `prs/<project>-<issue>/` — the pull request text and, where useful, the patch.
