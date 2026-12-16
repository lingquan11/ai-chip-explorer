[English](#english) | [中文](#中文)

![Agent Skill](https://img.shields.io/badge/Agent_Skill-111111?style=flat-square) ![License: MIT](https://img.shields.io/badge/License:_MIT-555555?style=flat-square)

---

## English

# Exploring AI Chip Subfields and Research Ideas

A Codex skill for beginners curious about AI hardware. It asks about your background and constraints first, then helps you map out AI chip subfields, try short hands-on exercises, or shape an early research idea. Its default academic and job-market context assumes undergraduates in mainland China, and you can point it at another field by supplying your own reading materials.

**Status: first draft.** Evaluation so far consists only of AI-simulated transcripts; the skill has not yet been loaded or tested in a live Codex session, and no real students have tried it. See [STATUS.md](STATUS.md).

**Contents**

- [What It Does](#what-it-does)
- [Installation](#installation)
- [Starter Prompts](#starter-prompts)
- [Limitations](#limitations)
- [Cases](#cases)
- [Directory](#directory)
- [License and Feedback](#license-and-feedback)

## What It Does

- **Map the field**: starts with a brief overview of AI chip subfields, then narrows down step by step based on your interests, prior coursework, available time, and computing setup.
- **Try zero-hardware mini-tasks**: offers short exercises in Chinese that run on an ordinary laptop or pen and paper—no dev boards to buy—so you can see what kind of day-to-day work you actually enjoy. If you don't feel like doing hand calculations, you can compare real job postings or plain-language role summaries instead, and stop whenever you want.
- **Shape research ideas**: if you don't have an idea yet, suggests a few scoped candidates fitted to your constraints; if you already have one, refines it in your own words without hijacking your topic, checks related papers, sketches an initial validation check, and organizes everything into an idea card you can keep verifying.
- **Adapt to other fields**: accepts files, web pages, or paper links you provide (or searches online when tools are enabled), stating what it actually read before mapping out subfields.

## Installation

This skill targets Codex; other agents have not been tested. The steps below **have not yet been verified in a live Codex session**:

1. Copy the entire `skills/ai-chip-explorer` folder (including `SKILL.md` and `references/`) into your Codex user skills directory: `%USERPROFILE%\.codex\skills\ai-chip-explorer` on Windows, or `~/.codex/skills/ai-chip-explorer` on macOS/Linux (if `CODEX_HOME` is set, use `$CODEX_HOME/skills/ai-chip-explorer`).
2. If a skill with the same name already exists there, compare the files before overwriting it.
3. Open a fresh Codex session, type `$ai-chip-explorer`, and describe what you want to explore.

Save your session continuation notes outside the skill folder so an update or reinstall does not overwrite them.

## Starter Prompts

```text
$ai-chip-explorer I'm a first-year Electronic Information student interested in AI chips, and I'm not sure what subfields exist. Could you give me an overview first and walk me through a short hands-on exercise?
```

```text
$ai-chip-explorer I'm looking into data movement in matrix multiplication and have a rough idea: ... Ask me about my background and constraints first, then help me analyze it.
```

```text
$ai-chip-explorer I want to explore robotics using the attached files and links. First tell me what you were actually able to read, then help me map out the main subfields.
```

## Limitations

- Outputs are exploratory guidance, not job-market forecasts, aptitude tests, or proof that a research idea is novel.
- Job-posting information goes stale quickly: always check a listing's location and posting date, and remember that one company's careers page does not represent the whole industry.
- Literature searches have partial coverage: finding no matching papers does not prove a problem is unexplored, and nothing here guarantees publication.
- Every transcript in [cases/](cases/README.md) is an AI simulation where AI agents played the student, the assistant, and the evaluator—without loading the skill inside Codex and with zero real users. Runs supplied with `SKILL.md` all scored `"partial"` overall (none achieved a full `"pass"`), so these simulations say nothing about reliability or real-world usefulness.

## Cases

[cases/README.md](cases/README.md) indexes 11 representative "friction point → response" transcripts alongside all 12 dated simulation batches.

## Directory

| Path | Contents |
|---|---|
| [skills/ai-chip-explorer/](skills/ai-chip-explorer/SKILL.md) | Skill definition (`SKILL.md`) and reference guides (`references/`) |
| [cases/](cases/README.md) | Simulated transcripts and case index |
| [evaluation/](evaluation/README.md) | Rubrics, personas, retrieval-log templates, real-user trial protocol, and summary scripts |
| [STATUS.md](STATUS.md) | Current verification status and open to-dos |
| [MAINTENANCE-LOG.md](MAINTENANCE-LOG.md) | Dated maintenance changelog and retest records |
| [MAINTENANCE-PROMPT.md](MAINTENANCE-PROMPT.md) | Maintenance prompt used with the repository's AI assistant |

## License and Feedback

Released under the [MIT License](LICENSE). Check upstream licenses before quoting or reusing content from external sources. If you run into a problem, please open an Issue in this repository with what went wrong, your environment, and steps to reproduce it.

---

## 中文

# AI 芯片方向探索与科研构思

一个 Codex Skill，给 AI 芯片方向的初学者当对话伙伴：先了解你的背景和目标，再帮你认识方向、做轻量体验，或围绕科研 idea 展开探索。默认面向中国大陆大学生，也可以换成你提供资料的其他行业。

**状态：第一版草稿。** 目前只有 AI 模拟对话，尚未在 Codex 中实测加载，也没有真实用户试用。详见 [STATUS.md](STATUS.md)。

**目录**

- [能做什么](#能做什么)
- [安装](#安装)
- [起手提示词](#起手提示词)
- [局限](#局限)
- [案例](#案例)
- [目录](#目录)
- [许可与反馈](#许可与反馈)

## 能做什么

- **认识方向**：先给一张简明全景，再按你的兴趣、基础、时间和设备逐步聊。
- **体验方向**：做不用买硬件、普通电脑或纸笔就能完成的中文小任务，边做边辨认自己喜欢哪种工作；不想算题时可改成阅读岗位职责或口语对照，说停就停。
- **探索科研 idea**：没有 idea 时按你的条件给少量候选；已有 idea 时沿你的表述收窄、查相近研究、设计初步验证，并整理成可继续核查的卡片。
- **切换行业**：提供文件、网页或论文链接，或在工具可用时让它查资料；它会先说明实际读到了什么。

## 安装

本项目优先面向 Codex，其他 agent 尚未验证。以下步骤**尚未在目标环境实测**：

1. 把 `skills/ai-chip-explorer` 整个文件夹（含 `SKILL.md` 和 `references/`）复制到 Codex 用户级技能目录：Windows 为 `%USERPROFILE%\.codex\skills\ai-chip-explorer`，macOS/Linux 为 `~/.codex/skills/ai-chip-explorer`；设置了 `CODEX_HOME` 时以其下的 `skills` 为准。
2. 目标目录已有同名技能时，先核对内容，不要直接覆盖。
3. 重新打开 Codex 会话，输入 `$ai-chip-explorer` 并描述需求。

续学便条请保存在 Skill 文件夹之外，以免更新或覆盖安装时丢失。

## 起手提示词

```text
$ai-chip-explorer 我是电子信息专业大一，对 AI 芯片感兴趣，但不清楚有哪些方向。请先帮我了解，再设计一个轻量体验。
```

```text
$ai-chip-explorer 我关注矩阵计算的数据搬运，有一个初步想法：……请先了解我的基础和条件，再帮我分析它。
```

```text
$ai-chip-explorer 我想探索机器人领域，附件和链接是我准备的资料。请说明实际读到的内容，并帮我梳理方向。
```

## 局限

- 输出是探索建议，不是就业预测、能力测评或科研创新性证明。
- 就业信息会过期：要核对岗位所在地区和发布时间，一家公司的招聘页不代表整个行业。
- 文献检索范围有限：找不到结果不等于没人研究，也不能保证能发表。
- [案例](cases/README.md)全部是 AI 模拟：由 AI 扮演用户、助手和评价者，没有在 Codex 中加载 Skill，也没有真实用户参与。加载 Skill 的场次整体评价都是「部分通过」，不能说明稳定性或真实效果。

## 案例

[cases/README.md](cases/README.md) 用一张表列出 11 个典型的「痛点 → 回应」，每行链接到完整对话；下面按日期列出全部测试批次。

## 目录

| 路径 | 内容 |
|---|---|
| [skills/ai-chip-explorer/](skills/ai-chip-explorer/SKILL.md) | Skill 本体：主文件和 `references/` 参考资料 |
| [cases/](cases/README.md) | 模拟对话记录与案例索引 |
| [evaluation/](evaluation/README.md) | 量规、角色设定、检索记录模板、真实试跑材料和汇总脚本 |
| [STATUS.md](STATUS.md) | 当前状态与待办 |
| [MAINTENANCE-LOG.md](MAINTENANCE-LOG.md) | 按日期的维护改动与复测记录 |
| [MAINTENANCE-PROMPT.md](MAINTENANCE-PROMPT.md) | 交给 AI 助理的维护提示词 |

## 许可与反馈

采用 [MIT License](LICENSE)。引用或复用外部项目内容前请核对相应许可。发现问题时，请记下问题、使用环境和复现方式，通过本仓库的 Issues 提交。
