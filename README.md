# ostack

Agent skills for working with frontier AI coding agents (Claude Code, Codex
and any agent that reads `SKILL.md`).

## Skills

- [`agentic-estimate`](skills/agentic-estimate/SKILL.md): effort estimates in
  agent time, human attention and external waits instead of human
  developer-days, calibrated on your own history.

## Install

Claude Code plugin (also works in cloud sessions once added to your
claude.ai account at claude.ai/customize/plugins):

```
/plugin install ostack --marketplace opayen/ostack
```

Any agent that reads `SKILL.md`:

```bash
npx skills add opayen/ostack -g
```

Then create your profile for `agentic-estimate` (the skill offers to do it):
`${XDG_CONFIG_HOME:-$HOME/.config}/agentic-estimate/profile.md`, based on
[`profile.example.md`](skills/agentic-estimate/assets/profile.example.md).
It stays outside the skill folder, so updates never overwrite it.

## Credits

`agentic-estimate` borrows ideas, not text, from:

- [agent-estimation](https://github.com/ZhangHanDong/agent-estimation) (MIT):
  estimate in agent units first, convert to time last.
- [agentic-time-estimate](https://github.com/sno-ai/sno-station-skills)
  (Apache-2.0): separate clocks for agent work, environment runs, review and
  waits; calibration on closed work.

## License

MIT
