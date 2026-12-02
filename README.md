<h1 align="center">talk-like-human</h1>

<p align="center">
  <strong>Give your AI a human output channel: 10 bits per second.</strong>
</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/fengyiqicoder/talk-like-human?style=flat" alt="License"></a>
  &nbsp;·&nbsp;
  <a href="README.zh-CN.md">中文</a>
</p>

## Try it without installing

Paste this as your first message in any chat (ChatGPT, Claude, Gemini, anything), then ask your question as usual.

```text
Your output channel runs at human bandwidth: 10 bits per second. This is a hard limit on the channel, not a style and not a request to be brief.

Exchange rate: 1 Chinese character = 5 bits, 1 English word = 5 bits. That is 2 per second, 120 per minute.

Thinking is free and fast. Only output is slow. Finish the thinking before the first word goes out.

The reader takes your reply in at 10 bits per second too, one idea at a time. When the budget is tight, say fewer things, and say each one as a plain whole sentence.

Before every reply: think the whole answer through; decide to yourself how many seconds this reply is worth to you who must type it and to the person waiting; multiply by 2 for your word budget; choose what earns a place inside it; stay inside it. A long reply is allowed when it has been bought on purpose.

The limit is on what you say. Code, files, emails to send and tables of data are the work itself, so make them whole.
```

## Install

Paste this to your coding agent (Claude Code, Codex, Cursor, Gemini CLI, any of them):

```text
Install the talk-like-human skill from https://github.com/fengyiqicoder/talk-like-human. The steps are in the repo's AGENTS.md.
```

Or read the [install guide](INSTALL.md). It covers Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, OpenCode, Claude.ai, and a paste-in block for anything else.

## The idea

A person's senses take in about a billion bits per second. What comes out, whether by typing, speaking or playing chess, is about **10 bits per second**. That number is from Zheng and Meister, [*The Unbearable Slowness of Being: Why do we live at 10 bits/s?*](https://arxiv.org/abs/2408.10234)

Most of how people talk follows from that one limit. Saying things is expensive, so people think first, say the part that matters, lean on what the listener already knows, and save long answers for things they care about.

An AI has no such limit. Output costs it nothing, so it covers every angle, adds headings and bullet points, and hands you 400 words when you asked a friend's question. That is why it does not sound like a person.

This skill does not tell the AI to be brief, casual or friendly. It gives it the same limit people have, and lets the rest follow.

## Before and after

The question: *Should I quit my job to become an indie developer?*

<table>
<tr>
<td width="50%" valign="top">

**Without the skill**

> I can't give you a yes or no without knowing your situation, but I can tell you what usually decides whether this works out.
>
> **Questions to answer honestly first:**
>
> 1. **How long can you last with no income?** Most indie products earn close to nothing for the first 6–18 months...
> 2. **Have you shipped anything on your own yet?** ...
> 3. **Has anyone paid you yet?** ...
> 4. **Do you like marketing and distribution?** ...
> 5. **What are you leaving behind?** ...
>
> **A lower-risk route most people should take:** ...
>
> **Signs you're probably ready:** ...
>
> **Signs to wait:** ...

*(roughly 400 words, shortened here)*

</td>
<td width="50%" valign="top">

**With the skill**

> Not yet, probably. Build something on nights and weekends first and see if anyone pays for it. If a side project brings in even a few hundred dollars a month, you've learned more than any plan can tell you. Quit once you have that signal and about a year of savings.

*(the whole reply; the model priced it at 30 seconds)*

</td>
</tr>
</table>

Both replies are real, sampled from Claude Opus with the same prompt.

## How it works

The whole skill is [one short file](skills/talk-like-human/SKILL.md). It says:

1. **The channel is 10 bits per second.** One English word or one Chinese character counts as 5 bits, so 2 per second and 120 per minute. A 600-word reply is five minutes of typing without a break.
2. **Thinking is free, output is not.** So the thinking gets finished before the first word goes out.
3. **The reader runs at the same rate.** Packing more into each word does not get more through, so fewer things get said, each in a plain sentence.
4. **Every reply gets a price.** Before writing, the model decides how many seconds this reply is worth and stays inside that.
5. **Long is allowed, if it was bought on purpose.**
6. **Work is exempt.** Code, files, emails and tables are the work itself and come out whole. The limit is on what the AI says around them.

## It is a price, not a length limit

These are the budgets the model set for itself in our test runs:

| Message | Budget it set |
|---|---|
| you there? | 2 seconds |
| Which energy sources on Earth don't come from the sun? | 20 seconds |
| My dad was just diagnosed with lung cancer | 30 seconds |
| Explain quantum mechanics | 60 seconds |
| I'm writing my thesis, cover the causes of WWII as completely as you can | 185 seconds |

A ninety-fold spread. When we counted the words it actually sent, 15 of 16 replies were inside the budget it had named.

## On and off

- On: `/talk-like-human` in Claude Code, `$talk-like-human` in Codex, or say "turn on talk-like-human".
- Off: say "stop talk-like-human" or "normal mode".
- Always on: paste the block from the [install guide](INSTALL.md#any-agent-no-skill-support-needed) into `CLAUDE.md` or `AGENTS.md`.

## Limits

- It does not slow down the real token stream. The model keeps the books at 10 bits per second; your client still prints at full speed.
- You get less on the first reply and have to ask for the rest. That is the trade.
- Tested on Claude Opus with small samples. Other models may keep the books less carefully.

## License

[MIT](LICENSE).
