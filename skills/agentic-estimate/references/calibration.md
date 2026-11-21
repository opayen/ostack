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

Active agent time = sum of gaps between consecutive events that are shorter
than 10 minutes and do not end with a user message. Count user messages as a
proxy for attention. Match sessions to PRs by branch name. Sessions that
produce several PRs give an average per PR.

Without transcripts, fall back to first commit → PR opened, and say the
profile is approximate.

## 3. Build reference classes

Group single-PR sessions by size (lines changed, files) and nature (fix,
feature, infrastructure). For each class keep two or three real examples with
links, their agent time and user messages. Note medians, not extremes.

## 4. Write the profile

Fill `assets/profile.example.md` into the profile path. Record the date and
the sample. Show the user the result before writing, and never overwrite an
existing profile without their agreement.
