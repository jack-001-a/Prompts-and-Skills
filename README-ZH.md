# Prompt to Proof · 从提问到验证

**简体中文** · [English](README.md)

从[四条提示词](prompts/)中选一条，追问 AI 的建议、排查性能瓶颈，或改善游戏画面。

想判断改动值不值得保留，可以[在项目中配置三个 Codex 技能](#在项目中使用-codex-技能)。配合 [`AGENTS.md`](AGENTS.md)，Codex 会参考项目已有的决定，和你一起明确取舍、定下验收标准，再用实测结果检验方案。

## 按任务选提示词

打开链接，把原文复制到对话里即可，无需安装。

| 提示词 | 原文语言 | 用法 |
| --- | --- | --- |
| [poteto · 追问建议](prompts/poteto-prompt/26-12-31.md) | 英文 | 等助手给出建议后，在同一段对话里追问它对这项决定有多大把握。 |
| [poteto · 性能优化](prompts/poteto-prompt/27-01-02.md) | 英文 | 先找出瓶颈，再根据硬件条件估算热点代码的性能上限，只保留有实测收益的优化。普通缺陷修复尽量保持简单。 |
| [xQc · 创建场景（简版）](prompts/xQc-prompt/SimplifiedPrompt-27-01-02.md) | 中文 | 将 `[你的游戏场景/关卡描述]` 换成具体描述，要求用基于物理的渲染（PBR）呈现材质、光照、反射和表面凹凸，并排展示前后效果。 |
| [xQc · 改进现有项目（增强版）](prompts/xQc-prompt/EnhancedPrompt-27-01-02.md) | 英文 | 要求先分析架构，再改进材质、光照、细节层次（LOD）和纹理流送，保留原有风格，并在相同条件下对比效果。 |

增强版会要求助手直接实施改动。如果只想评估方案，先把实施要求改为「列出建议、预计代价和验证方法，暂不修改文件」。

## 画面更真实了，转动镜头却卡顿，改动该留吗？

在 xQc 简版中填入「雨后的石板路，镜头贴近路面向前移动，再转向水中路灯的倒影」。提示词要求用视差遮蔽映射（POM）表现石缝的深度。

假设助手建议保留这项效果。你可以先用第一条 poteto 提示词问它有多大把握，再追问判断依据。

> 怎么判断卡顿是不是 POM 引起的？什么结果会让你建议关掉它？

三个技能各回答一个问题。以下数字仅用于演示验收方法，实际的帧时间预算由项目决定。

| 技能 | 要回答的问题 | 在石板路场景中的做法 |
| --- | --- | --- |
| [`$design-principles`](skills/design-principles/SKILL.md) | 画质和流畅度冲突时，优先考虑什么？ | 玩家操控镜头时优先保证流畅，必要时减少表面细节。离线渲染的宣传图可以优先追求画质。 |
| [`$project-goals`](skills/project-goals/SKILL.md) | 怎样才算通过验收？ | 近看时石缝的深浅比原版更清楚。走完同一条镜头路线，至少 99% 的帧耗时不超过 16.7 毫秒。两项都要满足。 |
| [`$empirical-research`](skills/empirical-research/SKILL.md) | 怎样验证效果和代价？ | 固定设备、分辨率和镜头路线，只切换 POM。重复测试，对比相同位置的截图和整段路线的逐帧耗时。 |

如果石缝更清楚且帧时间达标，就保留改动。如果只有 98% 的帧达标，画面再好也未通过验收。关掉 POM 后若仍然卡顿，可以把测量结果交给助手，用 poteto 性能优化提示词继续排查。

## 在项目中使用 Codex 技能

1. [下载并解压仓库](https://github.com/jack-001-a/Prompts-and-Skills/archive/refs/heads/main.zip)，或运行 `git clone https://github.com/jack-001-a/Prompts-and-Skills.git`。
2. 将 [`skills/`](skills/) 下的三个子目录复制到目标项目的 `.agents/skills/` 下，保留各自的 `SKILL.md`。
3. 将 [`AGENTS.md`](AGENTS.md) 放在目标项目根目录。如果已有同名文件，合并需要的规则，保留项目原有约定。

```text
你的项目/
├── AGENTS.md
└── .agents/
    └── skills/
        ├── design-principles/SKILL.md
        ├── project-goals/SKILL.md
        └── empirical-research/SKILL.md
```

在目标项目中新开一个 Codex CLI 会话，输入 `/skills` 确认三个技能都已列出。若有遗漏，检查路径中是否缺少 `.agents/` 或多了一层 `skills/`。详见 [Codex 技能加载规则](https://learn.chatgpt.com/docs/build-skills)和 [`AGENTS.md` 指南](https://learn.chatgpt.com/docs/agent-configuration/agents-md)。

### 让 Codex 选择技能

本仓库的 `AGENTS.md` 要求 Codex 在新项目开始时一起使用三个技能，后续任务按需选择。要求明确的小改动可以直接处理。

> 查看项目已有的画质和性能要求，设计一个最小对照实验，判断石板路是否值得开启 POM。列出还缺哪些数据，先给方案，暂不改代码。

### 指定一个技能

换到文本编辑器项目，也可以单独用一个技能来定义验收标准。

> $project-goals 请把「草稿打开更快」写成可验证的验收标准。给出一个通过的例子，再给出一个页面显示更快、用户却没能更早编辑最新正文的反例。

## 让后续任务沿用这次决定

沿用目标项目的文档结构。若项目还没有约定，等有值得复用的结论时再按需创建以下文件。

| 文件 | 记录内容 |
| --- | --- |
| `docs/design-principles.md` | 反复遇到的取舍、理由和例外，标明哪些决定只适用于这一次。 |
| `docs/project-goals.md` | 用户要完成的任务、各模块的检查项、当前基线和验收方法。 |
| `docs/research/<topic>.md` | 要验证的问题、对照方案、复现步骤、实测结果、局限和结论。将预测与实测分开写。 |

新证据改变决定时，更新原记录并说明原因。项目偏好留在项目里，记录中不要包含密钥等敏感信息。

## 许可证

[MIT](LICENSE) © 2026 jack-001-a
