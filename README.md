# Are We Lost?

English · [简体中文](README.zh-CN.md)

> I followed every step. I just can't remember what problem we're trying to solve.

**Are We Lost?** is an agent skill for long conversations. It helps you recover the goal, see where the work stands, and decide whether the current task is still worth doing.

In an ongoing Codex conversation, type `$are-we-lost` on its own or add the question that's been bothering you.

## How did a suggestion become a decision?

**You** · `$are-we-lost`

Yesterday I asked if caching might help. Today you're waiting for me to pick a Redis eviction policy. Did we ever figure out why the page takes six seconds to load?

**Assistant**

> **You can put the Redis decision on hold.** You asked whether caching might help. I put “add Redis” on the TODO list, and we spent the next few turns designing it.
>
> The goal was to see the task list within **2 seconds** of opening a project. In yesterday's trace, the browser waited **5.4 seconds** before it even requested the list. The API responded in **180 ms**. Even an instant response would have missed the target.
>
> We've narrowed down where the delay is. We still need to find out what the page was waiting for before it sent that request.

## Install for Codex

With Node.js and npx available, use the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) to install for your user across projects.

```bash
npx skills add read2001/are-we-lost --skill are-we-lost -g -a codex
```

For a manual install, [download the repository ZIP](https://github.com/read2001/are-we-lost/archive/refs/heads/main.zip), unzip it, and copy the entire [`skills/are-we-lost`](skills/are-we-lost) folder into `~/.agents/skills/`. For one project only, use that project's `.agents/skills/` directory. Choose just one installation method.

Type `$` in Codex and select **Are We Lost?**. If it doesn't appear, restart Codex. [Codex skills guide](https://learn.chatgpt.com/docs/build-skills)

## Why are we doing this again?

**You** · `$are-we-lost`

I've been away for a week. Didn't we pick the new model? Why are we running the old one again?

**Assistant**

> **We picked the model. Now we're checking a claim for the paper.** Did switching models make the support bot more accurate?
>
> Take the question “How long do I have to return an order?” The old bot said seven days. That's what its outdated guide said. Before we tested the new model, we replaced that guide. The new bot correctly said 30 days.
>
> Would the old model also get it right with the current guide? We're rerunning the same questions to find out. If the scores tie, we can't credit the model switch for the improvement we saw. You don't need to pick a model again.

## When to use it

| Ask | What the assistant checks |
| --- | --- |
| I've been away for a week. Where were we? | What was discussed, what actually shipped, and what still needs review. |
| Why are we so deep into this detail? | Which decision led here and what the answer would change. |
| Did I steer us in the wrong direction? | Whether the assumptions behind your suggestions, the assistant's advice, and the original plan still hold. |
| Can we take stock before revising the TODO list? | What to keep, reorder, or set aside, and which decisions need you. |

## What it can see

It starts with the conversation available to the assistant and can consult relevant plans and work products it has permission to read. It should flag gaps in the evidence. Invoked on its own, the skill defaults to read-only review and leaves edits and new tasks to you to authorize.

The [instructions](skills/are-we-lost/SKILL.md) ask the assistant to reply in your language. The skill contains no executable scripts.

[MIT License](LICENSE)
