# Prompts and Skills · 提示词与技能

**简体中文** | [English](README.md)

想追问一条建议有多大把握，可以直接使用 [poteto 提示词](prompts/poteto-prompt/poteto-26-12-31.md)。如果希望 Codex 在后续任务中沿用项目的决策依据，可以把[三个技能](skills/)和 [`AGENTS.md`](AGENTS.md) 加入项目。

## 追问一条建议

等助手给出建议后，把 [poteto 提示词](prompts/poteto-prompt/poteto-26-12-31.md)的原文粘贴到同一段对话里，询问它对这条建议有多大把握。无需安装技能。

要判断建议是否值得采纳，还可以追问依据。比如，助手建议给草稿加缓存时，可以这样问。

> 哪些证据支持给草稿加缓存？什么样的测试结果会让你改变建议？

## 三个技能怎么配合

假设你给编辑器加了缓存。草稿打开得更快了，刚保存的最后一段却不见了。这次优化能通过验收吗？

| 技能 | 要回答的问题 | 草稿缓存示例 |
| --- | --- | --- |
| [`$design-principles`](skills/design-principles/SKILL.md) | 目标冲突时，优先保住什么？ | 宁可多等一会儿，也要确保用户编辑的是最新正文。可重新生成的缩略图可以先用缓存。 |
| [`$project-goals`](skills/project-goals/SKILL.md) | 用户做到哪一步才算成功？ | 从点击草稿开始计时，直到最新正文可编辑。只要正文过期，就判定失败。 |
| [`$empirical-research`](skills/empirical-research/SKILL.md) | 哪些证据会改变决定？ | 用同一批草稿对比启用缓存前后的表现。首次打开、重复打开和编辑后重开时，都核对正文并记录耗时。 |

按这套标准，丢了最后一段的版本无法通过验收。即使正文完整，如果只是加载动画更早出现，用户也没有更早开始编辑。

## 在项目中安装技能

1. [下载仓库](https://github.com/jack-001-a/Prompts-and-Skills/archive/refs/heads/main.zip)并解压，或运行 `git clone https://github.com/jack-001-a/Prompts-and-Skills.git`。
2. 把 [`skills/`](skills/) 下的三个子目录复制到目标项目的 `.agents/skills/` 下，保留各自的 `SKILL.md`。
3. 把 [`AGENTS.md`](AGENTS.md) 放到目标项目根目录。已有同名文件时，合并需要的规则，保留项目原有约定。

```text
你的项目/
├── AGENTS.md
└── .agents/
    └── skills/
        ├── design-principles/SKILL.md
        ├── project-goals/SKILL.md
        └── empirical-research/SKILL.md
```

在目标项目里新开一个 Codex CLI 会话，输入 `/skills`，检查列表里是否有这三个技能。找不到时，先检查是否漏了 `.agents/` 或多套了一层 `skills/`。详见 [Codex 技能加载规则](https://developers.openai.com/codex/skills/)。

## 试一试

本仓库的 `AGENTS.md` 要求 Codex 在新项目开始时一起使用三个技能，后续任务按需选择。要求明确的小改动可以直接处理。

**让 Codex 选择技能**

> 我想给草稿加缓存。请先查看项目已有的决策记录，找出用户可能看到旧稿的情况。设计一个最小实验，说明什么结果会让你放弃缓存方案。先给方案，不改代码。

**指定一个技能**

> $project-goals 请把“草稿打开更快”写成可验证的验收标准。给出一个通过验收的例子，再给出一个页面变快却未通过验收的反例。

## 项目里的决策记录

优先沿用项目已有的文档结构。如果没有约定，等有值得复用的结论时，再按需创建以下文件。

| 文件 | 记录内容 |
| --- | --- |
| `docs/design-principles.md` | 长期适用的取舍、理由和例外，注明哪些决定只适用于这一次。 |
| `docs/project-goals.md` | 用户要完成的任务、各模块的检查项、当前基线和验收方法。 |
| `docs/research/<topic>.md` | 要验证的问题、对照方案、复现步骤、实测结果、局限和结论。将预测与实测分开写。 |

新证据改变决定时，更新原记录并说明原因。项目偏好留在项目里，记录中不要包含密钥等敏感信息。

## 许可证

[MIT](LICENSE) © 2026 jack-001-a
