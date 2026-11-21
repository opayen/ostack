# Building or refreshing the profile

Goal: reference tasks measured on the user's own history, so estimates anchor
on what their setup actually delivers. Ask the user before reading private
transcripts; ask only setup questions the data cannot answer (parallelism,
review habits), one at a time.

## 1. Collect merged changes

With GitHub CLI, from the repository the user works in most:

```bash
gh pr list --state merged --limit 150 \
  --json number,title,createdAt,mergedAt,additions,deletions,changedFiles,headRefName
```

`mergedAt - createdAt` measures review and integration waits, not effort.

## 2. Measure agent time

Commit timestamps understate effort: agents often commit at the end. Prefer
session transcripts when available:

- Claude Code: `~/.claude/projects/<project>/*.jsonl` (one file per session,
  each event has `timestamp`, `gitBranch` and `type`).
- Codex: `~/.codex/sessions/` (JSONL rollouts).

Active agent time = sum of the gaps between consecutive events, classified by
the event that ends the gap:

- a tool result: the agent was running a command (tests, build, local
  checks). Count it fully, up to 60 minutes, but use the command's own
  duration when the transcript records it: the gap may include a wait for
  the user to approve the command;
- any other agent event: count it when shorter than 10 minutes;
- a user message: the agent was waiting for the user. Exclude it.

Commands that only watch remote work (polling CI, waiting for a deploy) are
waits, not agent time: subtract them when they are visible, otherwise note
that the figures may include them. Count user messages as a proxy for
attention. Match sessions to PRs by branch name. Sessions that produce several
PRs give an average per PR.

Without transcripts, fall back to first commit → PR opened, and say the
profile is approximate.

## 3. Build reference classes

Group single-PR sessions by size (lines changed, files) and nature (fix,
feature, infrastructure). For each class keep two or three real examples with
links, their agent time and user messages. Note medians, not extremes.
Record shared capacity limits too (concurrent heavy checks per machine, CI
runner concurrency): they shape elapsed time.

## 4. Write the profile

Fill `assets/profile.example.md` into the profile path. Record the date and
the sample. Show the user the result before writing, and never overwrite an
existing profile without their agreement.
