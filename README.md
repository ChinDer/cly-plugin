# CLY Claude Code Plugin

CLY is a Claude Code plugin scaffold inspired by
`commands/ + agents/ + contexts/ + skills/` governed by the Edict-style collaboration model from [`edict`](https://github.com/cft0808/edict).

It keeps the plugin layout lightweight while adding a stronger multi-agent workflow:

- `taizi` for intake and scope distillation
- `zhongshu` for architecture and task planning
- `menxia` for mandatory review on complex work
- `shangshu` for dispatch and integration
- ministries for execution by domain

## Commands

- `/cly:what` route the request
- `/cly:do` fast lane for small changes
- `/cly:mission` full implementation workflow
- `/cly:batch` batch and parallel work
- `/cly:solution` output a technical solution without editing code by default

## Install

```bash
/plugin marketplace add https://github.com/<your-account>/cly-plugin
/plugin install cly@cly-plugin
```

Then merge [CLAUDE.example.md](./CLAUDE.example.md) into your local `~/.claude/CLAUDE.md`.
