[English](#english) | [中文](#中文)

![Agent Skill](https://img.shields.io/badge/Agent_Skill-111111?style=flat-square) ![License: MIT](https://img.shields.io/badge/License:_MIT-555555?style=flat-square)

---

## English

# Exploring AI Chip Directions and Research Ideas

A Codex Skill that acts as a conversation partner for beginners in the AI chip direction: it first learns about your background and goals, then helps you get to know the field, try lightweight hands-on exercises, or explore around a research idea. It defaults to undergraduate students in mainland China, and can be switched to another industry using materials you provide.

**Status: first draft.** So far there are only AI-simulated conversations; it has not yet been test-loaded in Codex, and no real users have tried it. See [STATUS.md](STATUS.md).

**Contents**

- [What It Can Do](#what-it-can-do)
- [Installation](#installation)
- [Starter Prompts](#starter-prompts)
- [Limitations](#limitations)
- [Cases](#cases)
- [Directory](#directory)
- [License and Feedback](#license-and-feedback)

## What It Can Do

- **Get to know the field**: start with a concise overview, then go step by step according to your interests, foundation, time and equipment.
- **Try the field**: small tasks in Chinese that need no purchased hardware — an ordinary computer or pen and paper is enough — while identifying which kind of work you enjoy; if you don't want calculation problems, switch to reading job descriptions or spoken-language comparisons, and stop whenever you say stop.
- **Explore research ideas**: with no idea yet, get a small number of candidates matched to your conditions; with an existing idea, narrow it down along your own wording, look up related research, design an initial validation, and organize it into a card you can keep checking.
- **Switch industries**: provide files, web pages or paper links, or let it look up materials when tools are available; it will first state what it actually read.

## Installation

This project primarily targets Codex; other agents have not been verified. The steps below **have not been tested in the target environment**:

1. Copy the whole `skills/ai-chip-explorer` folder (including `SKILL.md` and `references/`) into the Codex user-level skills directory: `%USERPROFILE%\.codex\skills\ai-chip-explorer` on Windows, `~/.codex/skills/ai-chip-explorer` on macOS/Linux; if `CODEX_HOME` is set, use the `skills` folder under it.
2. If a skill with the same name already exists in the target directory, compare the contents first — do not overwrite directly.
3. Reopen a Codex session, type `$ai-chip-explorer` and describe what you need.

Keep your continued-learning notes outside the Skill folder, so they are not lost when the Skill is updated or reinstalled over.

## Starter Prompts

```text
$ai-chip-explorer I am a first-year Electronic Information student interested in AI chips, but I do not know what directions exist. Please help me understand the field first, then design a lightweight hands-on experience.
```

```text
$ai-chip-explorer I am focused on data movement in matrix computation and have a rough idea: ... Please first learn about my background and constraints, then help me analyze it.
```

```text
$ai-chip-explorer I want to explore the robotics field; the attachments and links are materials I prepared. Please state what you actually read, and help me map out the directions.
```

## Limitations

- The output is exploration advice, not employment forecasts, aptitude assessment, or proof of research novelty.
- Employment information goes stale: check the job's location and posting date; one company's hiring page does not represent the whole industry.
- Literature search coverage is limited: finding no result does not mean nobody has studied it, and publication cannot be guaranteed.
- The [cases](cases/README.md) are all AI simulations: AI plays the user, the assistant and the evaluator; the Skill was not loaded in Codex and no real users took part. Sessions that did load the Skill were all rated "partially passed" overall, which says nothing about stability or real-world effect.

## Cases

[cases/README.md](cases/README.md) lists 11 typical "pain point → response" cases in a table, each row linking to the full conversation; below it, all test batches are listed by date.

## Directory

| Path | Contents |
|---|---|
| [skills/ai-chip-explorer/](skills/ai-chip-explorer/SKILL.md) | The Skill itself: the main file and the `references/` materials |
| [cases/](cases/README.md) | Simulated conversation records and the case index |
| [evaluation/](evaluation/README.md) | Rubrics, role settings, search-record templates, real trial-run materials and summary scripts |
| [STATUS.md](STATUS.md) | Current status and to-dos |
| [MAINTENANCE-LOG.md](MAINTENANCE-LOG.md) | Maintenance changes and retest records by date |
| [MAINTENANCE-PROMPT.md](MAINTENANCE-PROMPT.md) | The maintenance prompt given to the AI assistant |

## License and Feedback

Under the [MIT License](LICENSE). Before quoting or reusing content from external projects, check the corresponding license. When you find a problem, note the problem, your environment and the reproduction steps, and submit it through this repository's Issues.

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
