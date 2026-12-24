# Are We Lost?

English · [简体中文](README.zh-CN.md)

> We set out to help new hires file their first expense report. How did we end up comparing screen recorders?

**Are We Lost?** is an agent skill for long conversations. It helps you recover the goal, see where the work stands, and decide whether the current task is still worth doing.

Your assistant may have followed every instruction. Would you still choose the plan you made together?

## Try it

Type `$are-we-lost` in an ongoing Codex conversation, or add the part you're unsure about.

```text
$are-we-lost I thought we picked a solution. Are you waiting on me, or is there still something we need to verify?
```

### One question, two answers

Take the screen recorder question. New hires need to file an expense report on their own by Friday. The first draft of the guide is ready.

**If a video only came up as a possibility**, the assistant might say this.

> You're ready to test the guide with a new hire. We started comparing recorders because you mentioned making a video someday. Friday's test is whether someone can file an expense report unaided. Ask one new hire to follow the draft and note the first place they get stuck. You can skip the software decision for now.

**If remote onboarding now requires a captioned video**, the recommendation changes.

> We're on track. The question is whether you can deliver captions. Record one minute with the tool you already have and try exporting the captions. If that works, stop comparing tools and get back to testing the guide.

## Install for Codex

With Node.js and npx available, use the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) to install for your user across projects.

```bash
npx skills add read2001/are-we-lost --skill are-we-lost -g -a codex
```

For a manual install, [download the repository ZIP](https://github.com/read2001/are-we-lost/archive/refs/heads/main.zip), unzip it, and copy the entire [`skills/are-we-lost`](skills/are-we-lost) folder into `~/.agents/skills/`. For one project only, use that project's `.agents/skills/` directory. Choose just one installation method.

Type `$` in Codex and select **Are We Lost?**. If it doesn't appear, restart Codex. [Codex skills guide](https://learn.chatgpt.com/docs/build-skills)

## When to use it

| Ask | What the assistant checks |
| --- | --- |
| I've been away for a week. Where were we? | What was discussed, what actually shipped, and what still needs review. |
| Why are we so deep into this detail? | Which decision led here and what the answer would change. |
| Did I steer us in the wrong direction? | Whether the assumptions behind your suggestions, the assistant's advice, and the original plan still hold. |
| Can we take stock before revising the TODO list? | What to keep, reorder, or set aside, and which decisions need you. |

## What it can see

It starts with the conversation available to the assistant and can consult relevant plans and work products it has permission to read. It should flag gaps in the evidence. Invoked on its own, the skill defaults to read-only review and leaves edits and new tasks to you to authorize.

The [instructions](skills/are-we-lost/SKILL.md) are written in Chinese and ask the assistant to reply in your language. The skill contains no executable scripts.

[MIT License](LICENSE)
