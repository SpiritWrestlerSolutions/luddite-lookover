# Luddite Lookover

A plain-language audit skill for AI coding agents. It scans text for the places a chosen reader will not follow, jargon from the wrong field, confusing copy, vague or misplaced error messages, dead-end flows, and hands back a compiled list of fixes calibrated to that reader.

The name is a joke. The tool is not.

## The idea

Jargon is not a property of a word, it is a property of the gap between a word and a reader. "null" is plain to a developer and a wall to a marketer; "force majeure" is plain to a lawyer and a wall to a tenant. So the skill decides nothing until you tell it who the reader is.

You give it an **audience contract**: who reads this, which vocabulary they already know (left alone), which vocabulary is foreign to them (translated or glossed), and how carefully they read. Everything the skill flags follows from that contract. It does not dumb writing down, it makes sure every word is earned for the one person who has to read it.

## Requirements

- Any AI coding agent that supports the [Agent Skills](https://agentskills.io) open standard. That includes Claude Code, GitHub Copilot (VS Code, CLI, and cloud), Cursor, OpenAI Codex, Gemini CLI, and a growing list of others.
- Nothing else. This skill is pure instructions: no scripts, no network access, nothing to execute. You can read the whole thing in `SKILL.md` before you decide to trust it.

## Install

It is the same folder for every tool, only the destination changes. Drop the `luddite-lookover/` folder (the one containing `SKILL.md`) into your agent's skills directory:

| Agent | Skills directory | Invoke |
|---|---|---|
| Claude Code | `~/.claude/skills/` (all projects) or `.claude/skills/` (one repo) | `/luddite-lookover`, or just describe the job |
| GitHub Copilot (VS Code, CLI, cloud) | `~/.copilot/skills/` or `~/.claude/skills/`; per-repo `.github/skills/`, `.claude/skills/`, or `.agents/skills/` | `/luddite-lookover`, or `/skills` to manage |
| OpenAI Codex CLI | `.codex/skills/` | by name, or automatically |
| Gemini CLI | `.gemini/skills/` | by name |
| Cursor | `.cursor/skills/` | `/luddite-lookover` (invoke manually) |
| Other Agent Skills adopters | that tool's skills folder | varies |

If your tool is not listed, it likely still works, since this follows the [Agent Skills](https://agentskills.io) open standard. Confirm the exact folder in your tool's own docs.

After copying, restart the agent if its skills folder did not exist before, then ask "what skills are available?" (or run `/skills`) to confirm it loaded.

**From the packaged file:** a `.skill` file is a zip. Unzip it into any of the directories above, for example:

```bash
unzip luddite-lookover.skill -d ~/.claude/skills/
```

## Use

Two ways:

- **Just describe the job.** "Check this file for jargon and unclear error messages a non-technical user wouldn't follow." If the description matches, the agent reaches for the skill on its own.
- **Call it directly:** `/luddite-lookover`

Either way, the first thing it does is establish the audience contract. Have an answer ready for who the reader is, or let it infer one from the text and correct it.

By default it flags problems and suggests fixes rather than rewriting in place, so you keep the final call on wording. Ask for an "apply" or "repair" pass when you want it to make the edits.

## What it will not do

- Flag terms your reader already knows. Native vocabulary is left alone.
- Touch a different audience's correct jargon. A specialist term shown only to the specialists who need it is out of scope.
- Rewrite your voice. This is a clarity audit, not a style rewrite.

## License

MIT. Use it, fork it, adapt the audience contract to your own field.
