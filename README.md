# Prompt to Proof

[简体中文](README-ZH.md) · **English**

Choose from [four prompts](prompts/) to question an AI recommendation, track down a performance bottleneck, or improve a game scene.

To decide which changes to keep, [set up the three Codex skills](#set-up-the-codex-skills) in your project. Together with [`AGENTS.md`](AGENTS.md), they help Codex use earlier decisions to weigh trade-offs, agree on acceptance criteria with you, and test the proposal against those criteria.

## Choose a prompt

Open a link and paste the prompt into your conversation. No installation is required.

| Prompt | Original language | How to use it |
| --- | --- | --- |
| [poteto · Question a recommendation](prompts/poteto-prompt/26-12-31.md) | English | After the assistant makes a recommendation, ask in the same conversation how strongly it stands behind that decision. |
| [poteto · Optimize performance](prompts/poteto-prompt/27-01-02.md) | English | Ask for the root cause. On hot paths, estimate hardware limits and keep only changes with measured gains. Keep routine bug fixes simple. |
| [xQc · Create a scene (short)](prompts/xQc-prompt/SimplifiedPrompt-27-01-02.md) | Chinese | Replace `[你的游戏场景/关卡描述]` with a description of your scene or level. Ask for physically based rendering (PBR), realistic lighting and reflections, surface depth, and a side-by-side comparison. |
| [xQc · Upgrade an existing project (enhanced)](prompts/xQc-prompt/EnhancedPrompt-27-01-02.md) | English | Ask the assistant to review the architecture, then improve materials, lighting, level of detail (LOD), and texture streaming. Preserve the visual style and compare both versions under identical conditions. |

The enhanced xQc prompt asks the assistant to implement the changes. For a review only, replace that instruction with “List the proposed changes, expected costs, and how to test them. Leave the files unchanged.”

## The scene looks better, but the camera stutters. Keep the change?

Try the short xQc prompt with “A cobblestone street after rain. The camera glides low over the stones, then turns toward a streetlight reflected in a puddle.” The prompt calls for parallax occlusion mapping (POM) to give the gaps between stones a sense of depth.

If the assistant recommends keeping the effect, use the first poteto prompt to ask how confident it is. Then follow up with a question about evidence.

> How can we tell whether POM causes the stutter? What result would make you turn it off?

Each skill addresses a different part of that decision. The numbers below are illustrative. Set a frame budget that fits your project.

| Skill | Question | How it applies to the street scene |
| --- | --- | --- |
| [`$design-principles`](skills/design-principles/SKILL.md) | What takes priority when visual detail costs frame time? | Favor smooth motion while the player controls the camera, even if the stones lose some detail. An offline promotional render can favor image quality. |
| [`$project-goals`](skills/project-goals/SKILL.md) | What counts as success? | The depth of the gaps between stones is easier to see than in the original close-up. At least 99% of frames take 16.7 ms or less along the camera path. Both conditions must hold. |
| [`$empirical-research`](skills/empirical-research/SKILL.md) | How do we measure the benefit and cost? | Use the same device, resolution, and camera path. Toggle only POM. Repeat each run and compare matching screenshots and frame times across the entire path. |

Keep the change if the depth is clearer and frame times meet the target. If only 98% of frames meet the budget, the change fails even with a better screenshot. If the stutter persists with POM off, give the assistant the measurements and use the poteto performance prompt to investigate further.

## Set up the Codex skills

1. [Download and extract the repository](https://github.com/jack-001-a/Prompts-and-Skills/archive/refs/heads/main.zip) or run `git clone https://github.com/jack-001-a/Prompts-and-Skills.git`.
2. Copy the three directories inside [`skills/`](skills/) into `.agents/skills/` in your project. Keep each `SKILL.md` in its own directory.
3. Copy [`AGENTS.md`](AGENTS.md) to your project root. If the file already exists, merge the relevant instructions and preserve your project’s conventions.

```text
your-project/
├── AGENTS.md
└── .agents/
    └── skills/
        ├── design-principles/SKILL.md
        ├── project-goals/SKILL.md
        └── empirical-research/SKILL.md
```

Start a new Codex CLI session in your project and run `/skills`. Check that all three skills appear. If any are missing, look for a missing `.agents/` or an extra `skills/` in the path. See [how Codex finds skills](https://learn.chatgpt.com/docs/build-skills) and [how it reads `AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

### Let Codex choose the skills

This repository’s `AGENTS.md` tells Codex to use all three skills together when starting a project. For later tasks, Codex can pick the relevant skills and handle small, fully specified edits directly.

> Review the project’s visual and performance requirements. Design the smallest comparison that would tell us whether to enable POM on the cobblestones. Identify any missing data. Give me the plan first and leave the code unchanged.

### Ask for one skill

In a text editor project, you can use one skill to define acceptance criteria.

> $project-goals Turn “drafts open faster” into testable acceptance criteria. Give me one example that passes and one that fails because the page appears sooner but users still have to wait just as long to edit their latest text.

## Carry decisions into future tasks

Follow your project’s documentation conventions. If there are none, create these files as needed once you have findings worth reusing.

| File | What to record |
| --- | --- |
| `docs/design-principles.md` | Recurring trade-offs, the reasons behind them, and exceptions. Flag decisions that apply only once. |
| `docs/project-goals.md` | What users need to accomplish, checks for each affected component, current baselines, and how to verify success. |
| `docs/research/<topic>.md` | The question, alternatives, reproduction steps, observations, limitations, and conclusion. Keep predictions separate from measurements. |

When new evidence changes a decision, update the original record and explain why. Keep project preferences in the project and leave secrets out of the records.

## License

[MIT](LICENSE) © 2026 jack-001-a
