# Agentic estimate profile

Copy to `${XDG_CONFIG_HOME:-$HOME/.config}/agentic-estimate/profile.md`
(or point `$AGENTIC_ESTIMATE_PROFILE` to it) and replace every value.

Calibrated on: YYYY-MM-DD, from N merged changes in <repository>.

## Setup

- Agents and models: e.g. Claude Code and Codex on frontier models.
- Parallelism: e.g. up to 5 sessions at once, one worktree each.
- Checks: e.g. local impact-based tests, full CI on each PR.
- Review: e.g. one cross-provider agent review per PR, user reads the summary.
- Integration: e.g. user merges batches a few times a day.

## Reference tasks

Agent = active session time (idle gaps and waits for the user excluded).
You = number of user messages and typical attention.

| Class | Example (link) | Size | Agent | You |
|---|---|---|---|---|
| XS | <PR> config change | 10 lines | 5 min | 1 message |
| S | <PR> focused fix + test | 80 lines | 20 min | 2–3 messages |
| M | <PR> feature with tests | 400 lines | 50 min | 5 messages |
| L | <PR> cross-cutting change | 1,500 lines | 90 min | 10 messages |

## User attention

- Per decision: e.g. ~3 min when the options are laid out.
- Per review summary: e.g. ~5 min.
- Manual checks: e.g. ~10 min in a browser.

## Waits

- CI run: e.g. ~15 min.
- Deployment to staging: e.g. ~20 min.
- Merge after PR opened: e.g. median 1 h (batch integration).

## Notes

Known slow spots (heavy end-to-end suites, flaky services) or fast paths.
