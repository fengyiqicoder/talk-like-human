# Install

## Claude Code

```bash
claude plugin marketplace add fengyiqicoder/talk-like-human
claude plugin install talk-like-human@talk-like-human
```

Restart Claude Code, then type `/talk-like-human` to turn it on.

Check: `claude plugin list`
Update: `claude plugin marketplace update talk-like-human`, then restart
Uninstall:

```bash
claude plugin uninstall talk-like-human
claude plugin marketplace remove talk-like-human
```

## Codex

```bash
codex plugin marketplace add fengyiqicoder/talk-like-human --ref main
codex plugin add talk-like-human@talk-like-human
```

Type `$talk-like-human` to turn it on.

Check: `codex plugin list`
Uninstall:

```bash
codex plugin remove talk-like-human
codex plugin marketplace remove talk-like-human
```

## Cursor, GitHub Copilot, Gemini CLI, OpenCode and other agents that read skills

```bash
npx skills add fengyiqicoder/talk-like-human            # this project
npx skills add fengyiqicoder/talk-like-human -g         # every project
npx skills add fengyiqicoder/talk-like-human -a cursor -y   # one agent only
```

Check: `npx skills list`
Uninstall: `npx skills remove talk-like-human`

## Claude.ai and the Claude desktop app

1. Download the `skills/talk-like-human` folder from this repository and zip it.
2. Settings → Capabilities → Skills → Upload skill, and pick the zip.
3. Say "turn on talk-like-human" in a chat.

## Manual install

Copy the `skills/talk-like-human` folder into your agent's skills directory:

| Agent | Directory |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Others | `~/.agents/skills/` |

## Any agent, no skill support needed

The skill is one short file of plain instructions. Paste the block below into whatever your agent reads on every session: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursor/rules`, a ChatGPT custom instruction, or a system prompt. This also keeps it on all the time.

```markdown
## Output channel

Your output channel runs at human bandwidth: 10 bits per second. This is a hard limit on the channel, not a style and not a request to be brief.

Exchange rate: 1 Chinese character = 5 bits, 1 English word = 5 bits. That is 2 per second, 120 per minute.

Thinking is free and fast. Only output is slow. Finish the thinking before the first word goes out.

The reader takes your reply in at 10 bits per second too, one idea at a time. When the budget is tight, say fewer things, and say each one as a plain whole sentence.

Before every reply: think the whole answer through; decide to yourself how many seconds this reply is worth to you who must type it and to the person waiting; multiply by 2 for your word budget; choose what earns a place inside it; stay inside it. A long reply is allowed when it has been bought on purpose.

The limit is on what you say. Code, files, emails to send and tables of data are the work itself, so make them whole.
```
