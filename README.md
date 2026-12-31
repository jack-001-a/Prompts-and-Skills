# Prompts and Skills

[简体中文](README-ZH.md) | **English**

Use the [poteto prompt](prompts/poteto-prompt/poteto-26-12-31.md) to question a recommendation in an ongoing conversation. For decisions that span multiple tasks, add the [three Codex skills](skills/) and [`AGENTS.md`](AGENTS.md) to your project.

## Revisit a recommendation

Once the assistant has proposed a course of action, paste the [poteto prompt](prompts/poteto-prompt/poteto-26-12-31.md) into the same conversation. It asks how strongly the assistant stands behind its advice. No installation is required.

For a decision you can check, follow up with a question about evidence. For example, if the assistant recommends caching drafts, ask the following question.

> What evidence supports caching? What result would make you change your recommendation?

## How the skills work together

Suppose you add caching to a text editor. Drafts open faster, but the last paragraph you saved is missing. Should the change pass review?

| Skill | Key question | Draft caching example |
| --- | --- | --- |
| [`$design-principles`](skills/design-principles/SKILL.md) | When goals conflict, what takes priority? | Wait a little longer if needed to make sure users edit the latest text. A cached thumbnail is fine while the editor regenerates it. |
| [`$project-goals`](skills/project-goals/SKILL.md) | What must users be able to do for the change to succeed? | Measure the time from clicking a draft until the latest text is editable. Stale text fails the check. |
| [`$empirical-research`](skills/empirical-research/SKILL.md) | What evidence would change the decision? | Test the same drafts with caching on and off. Open each draft, reopen it, then edit, save, and reopen it again. Check the text and record the time at each step. |

The missing paragraph means the change fails. Even if every paragraph is there, a loading spinner that appears sooner doesn’t tell you whether users can start editing sooner.

## Set up the skills in your project

1. [Download and extract the repository](https://github.com/jack-001-a/Prompts-and-Skills/archive/refs/heads/main.zip) or run `git clone https://github.com/jack-001-a/Prompts-and-Skills.git`.
2. Copy the three directories inside [`skills/`](skills/) into `.agents/skills/` in your project. Keep each `SKILL.md` in its own directory.
3. Copy [`AGENTS.md`](AGENTS.md) to your project root. If the file already exists, merge the relevant instructions and keep your existing project conventions.

```text
your-project/
├── AGENTS.md
└── .agents/
    └── skills/
        ├── design-principles/SKILL.md
        ├── project-goals/SKILL.md
        └── empirical-research/SKILL.md
```

Start a new Codex CLI session in your project and run `/skills`. Check that all three skills appear. If any are missing, look for a missing `.agents/` directory or an extra `skills/` directory in the path. See [how Codex discovers skills](https://developers.openai.com/codex/skills/).

## Try it

This repository’s `AGENTS.md` tells Codex to use all three skills when starting a new project. For later tasks, Codex selects the relevant skills and can make small, fully specified edits directly.

**Let Codex choose the skills**

> I want to cache drafts. Review the project’s existing decisions and identify when users might see an outdated draft. Design the smallest experiment that could settle whether caching is worthwhile. What result would make you drop the idea? Give me the plan first and leave the code unchanged.

**Ask for a specific skill**

> $project-goals Turn “drafts open faster” into testable acceptance criteria. Give me one example that passes and one that fails even though the page appears sooner.

## Record decisions in the project

Follow the project’s existing documentation conventions. If there are none, create these files as needed when you have findings worth reusing.

| File | What to record |
| --- | --- |
| `docs/design-principles.md` | Recurring trade-offs, the reasons behind them, and exceptions. Flag decisions that apply only once. |
| `docs/project-goals.md` | What users need to accomplish, checks for each affected component, current baselines, and how to verify success. |
| `docs/research/<topic>.md` | The question, alternatives, reproduction steps, observations, limitations, and conclusion. Keep predictions separate from measured results. |

When new evidence changes a decision, update the original record and explain why. Keep project preferences in the project and leave secrets out of the records.

## License

[MIT](LICENSE) © 2026 jack-001-a
