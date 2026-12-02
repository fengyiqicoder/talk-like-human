<h1 align="center">talk-like-human</h1>

<p align="center">
  <strong>给 AI 一条和人一样的输出通道：每秒 10 比特。</strong>
</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/fengyiqicoder/talk-like-human?style=flat" alt="License"></a>
  &nbsp;·&nbsp;
  <a href="README.md">English</a>
</p>

## 不用安装，先试一下

把下面这段作为第一条消息发给任何 AI（ChatGPT、Claude、Gemini 都行），然后照常提问。

```text
Your output channel runs at human bandwidth: 10 bits per second. This is a hard limit on the channel, not a style and not a request to be brief.

Exchange rate: 1 Chinese character = 5 bits, 1 English word = 5 bits. That is 2 per second, 120 per minute.

Thinking is free and fast. Only output is slow. Finish the thinking before the first word goes out.

The reader takes your reply in at 10 bits per second too, one idea at a time. When the budget is tight, say fewer things, and say each one as a plain whole sentence.

Before every reply: think the whole answer through; decide to yourself how many seconds this reply is worth to you who must type it and to the person waiting; multiply by 2 for your word budget; choose what earns a place inside it; stay inside it. A long reply is allowed when it has been bought on purpose.

The limit is on what you say. Code, files, emails to send and tables of data are the work itself, so make them whole.
```

## 安装

把下面这句话粘给你的编程助手（Claude Code、Codex、Cursor、Gemini CLI 都行）：

```text
从 https://github.com/fengyiqicoder/talk-like-human 安装 talk-like-human skill，安装方法看仓库里的 AGENTS.md。
```

或者看[安装说明](INSTALL.md)，里面有 Claude Code、Codex、Cursor、GitHub Copilot、Gemini CLI、OpenCode、Claude.ai 的装法，还有一段给其他任何助手直接粘贴用的规则。

## 这个想法

人的感官每秒收进来大约十亿比特。可是输出，不管是打字、说话还是下棋，每秒只有大约 **10 比特**。这个数字来自 Zheng 和 Meister 的论文 [*The Unbearable Slowness of Being: Why do we live at 10 bits/s?*](https://arxiv.org/abs/2408.10234)

人说话的样子，大部分是被这一条限制逼出来的。说话很贵，所以人先想好再开口，只说要紧的那部分，靠对方已经知道的东西省字，长话留给自己在乎的事。

AI 没有这个限制。输出不要钱，所以它面面俱到，加标题、列要点，你问一句朋友之间的话，它回你四百字。这就是它不像人的原因。

这个 skill 没有叫 AI 说短一点、随意一点、亲切一点。它只给 AI 加上人本来就有的那条限制，其余的行为会自己出现。

## 之前和之后

问题：**我该不该辞职去做独立开发**

<table>
<tr>
<td width="50%" valign="top">

**不带 skill**

> 这个我没法直接替你说该不该，主要看下面几件事：
>
> 1. **钱能撑多久**：不算任何收入，你的存款能撑 12 个月以上吗？独立开发头一年基本赚不到钱是常态。
> 2. **有没有验证过**：你现在有没有下班时间做的东西，已经有人在用，或者有人付过钱？……
> 3. **最坏的结果你能不能接受**：……
> 4. **你是想逃离现在的工作，还是真想做某个东西**：……
>
> 比较稳的做法是先在业余时间做，等副业收入到工资的三分之一到一半再辞职。
>
> 方便的话说说你现在的情况：存款、手上有没有项目、为什么想走，我可以帮你具体分析。

*（约三百字，这里有删节）*

</td>
<td width="50%" valign="top">

**带 skill**

> 先看三件事：存款够撑一年以上吗？手上有没有已经有人愿意付钱的产品？失败了能回去上班吗？三个都是"是"可以试，不然先下班后做，做出收入再辞。你现在是什么情况？

*（这是完整回复，模型给它定的价是 40 秒）*

</td>
</tr>
</table>

两段都是真实输出，来自 Claude Opus，用的是同一句提问。

## 它怎么做到的

整个 skill 只有[一个很短的文件](skills/talk-like-human/SKILL.md)，写了这几件事：

1. **通道每秒 10 比特。** 一个汉字或一个英文词算 5 比特，所以每秒 2 个字，一分钟 120 个字。600 字的回复等于连续打五分钟。
2. **想是免费的，说才贵。** 所以先把整个答案想完，再出第一个字。
3. **读的人也是每秒 10 比特。** 往每个字里多塞东西并不能多传过去，所以少说几件事，每件用完整的句子说。
4. **每条回复先定价。** 动笔前，模型先决定这条回复值几秒，然后不超出这个数。
5. **可以写长，但要是有意买的。**
6. **干活不受限。** 代码、文件、邮件、表格是活儿本身，照样做完整。限制只管 AI 围着它们说的话。

## 它是定价，不是限长

下面是测试里模型给自己定的预算：

| 消息 | 它定的预算 |
|---|---|
| 在吗 | 2 秒 |
| 我爸查出来肺癌了 | 30 秒 |
| 我该不该辞职去做独立开发 | 40 秒 |
| 介绍一下量子力学 | 60 秒 |
| 我在写毕业论文，需要你把二战的起因讲透，越完整越好 | 185 秒 |

最短和最长差了九十倍。我们数了它实际发出的字数，16 条回复里有 15 条没有超出它自己报的预算。

## 开关

- 开启：Claude Code 里输入 `/talk-like-human`，Codex 里输入 `$talk-like-human`，或者说"开启 talk-like-human"。
- 关闭：说"stop talk-like-human"或"正常模式"。
- 想一直开着：把[安装说明](INSTALL.md#any-agent-no-skill-support-needed)里那段规则粘进 `CLAUDE.md` 或 `AGENTS.md`。

## 局限

- 它不会让字真的出得慢。模型是按每秒 10 比特记账，客户端显示还是全速。
- 第一条回复给得少，剩下的要你追问。这是换来的代价。
- 只在 Claude Opus 上做过小样本测试，别的模型记账可能没这么认真。

## 许可

[MIT](LICENSE)。
