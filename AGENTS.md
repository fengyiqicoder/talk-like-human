# Notes for agents

This is the agent guide for talk-like-human ([fengyiqicoder/talk-like-human](https://github.com/fengyiqicoder/talk-like-human)). When a user asks you to install this skill, do the following.

## Install

1. Work out which agent you are running in and follow the matching section of `INSTALL.md`:
   - Claude Code: `claude plugin marketplace add fengyiqicoder/talk-like-human`, then `claude plugin install talk-like-human@talk-like-human`
   - Codex: `codex plugin marketplace add fengyiqicoder/talk-like-human --ref main`, then `codex plugin add talk-like-human@talk-like-human`
   - Other agents that read skills: `npx skills add fengyiqicoder/talk-like-human`
   - If none of these commands exist: copy the `skills/talk-like-human` folder into the agent's skills directory (see "Manual install" in `INSTALL.md`)
   - If the agent has no skill support at all: add the block under "Any agent, no skill support needed" in `INSTALL.md` to the file it reads every session
2. Tell the user it is installed and how to turn it on: `/talk-like-human` in Claude Code, `$talk-like-human` in Codex, or the words "turn on talk-like-human".
3. If the user wants it on all the time, add the block from "Any agent, no skill support needed" in `INSTALL.md` to their `CLAUDE.md` or `AGENTS.md`. Tell them what you are adding before you edit those files.

Do not read secrets, unrelated config in the home directory, or other unrelated files. Run only the commands the install needs.

## Repository layout

| Path | Purpose |
|---|---|
| `skills/talk-like-human/SKILL.md` | The skill. The only source of its behaviour |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |
| `.codex-plugin/`, `.agents/plugins/` | Codex plugin manifests |
| `README.md`, `README.zh-CN.md`, `INSTALL.md` | User docs and install steps |

To change behaviour, edit `skills/talk-like-human/SKILL.md` first. Keep the version number the same across the manifests.
