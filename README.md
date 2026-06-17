# Luddite Lookover

A plain-language audit skill for [Claude Code](https://code.claude.com). It scans text for the places a chosen reader will not follow, jargon from the wrong field, confusing copy, vague or misplaced error messages, dead-end flows, and hands back a compiled list of fixes calibrated to that reader.

The name is a joke. The tool is not.

## The idea

Jargon is not a property of a word, it is a property of the gap between a word and a reader. "null" is plain to a developer and a wall to a marketer; "force majeure" is plain to a lawyer and a wall to a tenant. So the skill decides nothing until you tell it who the reader is.

You give it an **audience contract**: who reads this, which vocabulary they already know (left alone), which vocabulary is foreign to them (translated or glossed), and how carefully they read. Everything the skill flags follows from that contract. It does not dumb writing down, it makes sure every word is earned for the one person who has to read it.

## Requirements

- Claude Code, or any tool that supports the [Agent Skills](https://agentskills.io) open standard.
- Nothing else. This skill is pure instructions: no scripts, no network access, nothing to execute. You can read the whole thing in `SKILL.md` before you decide to trust it.

## Install

**Personal (available in every project):**

```bash
mkdir -p ~/.claude/skills/luddite-lookover
# then copy SKILL.md into that folder, so you have:
# ~/.claude/skills/luddite-lookover/SKILL.md
```

If `~/.claude/skills/` did not exist before, restart Claude Code once so it starts watching the new folder.

**Project (shared with one repo):**

Copy the `luddite-lookover/` folder into the repo's `.claude/skills/` directory and commit it. Everyone who works in that repo gets the skill.

**From the packaged file:**

```bash
unzip luddite-lookover.skill -d ~/.claude/skills/
```

A `.skill` file is a zip, so this drops the `luddite-lookover/` folder into your skills directory.

To confirm it loaded, ask Claude Code "what skills are available?", or type `/` to see it in the menu.

## Use

Two ways:

- **Just describe the job.** "Check this file for jargon and unclear error messages a non-technical user wouldn't follow." If the description matches, Claude reaches for the skill on its own.
- **Call it directly:** `/luddite-lookover`

Either way, the first thing it does is establish the audience contract. Have an answer ready for who the reader is, or let it infer one from the text and correct it.

By default it flags problems and suggests fixes rather than rewriting in place, so you keep the final call on wording. Ask for an "apply" or "repair" pass when you want it to make the edits.

## What it will not do

- Flag terms your reader already knows. Native vocabulary is left alone.
- Touch a different audience's correct jargon. A specialist term shown only to the specialists who need it is out of scope.
- Rewrite your voice. This is a clarity audit, not a style rewrite.

## License

MIT. Use it, fork it, adapt the audience contract to your own field.
