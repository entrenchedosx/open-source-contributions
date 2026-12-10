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

## Branch without a pull request

`honojs/hono` issue [#5722](https://github.com/honojs/hono/issues/5722):
`parseAccept` gave `q=NaN` the weight 0 and `q=nan` the weight 1. The fix and
the test are on branch
[`fix/accept-unparseable-q`](https://github.com/entrenchedosx/hono/tree/fix/accept-unparseable-q),
and the reasoning is in a comment on the issue. This repository refuses pull
request creation for the account, so the work stays on the branch.

## Files

- [`CONTRIBUTION_TRACKER.md`](CONTRIBUTION_TRACKER.md) — full record: ranking of
  the reviewed projects, each contribution, test output and next actions.
- `prs/<project>-<issue>/` — the pull request text and, where useful, the patch.
