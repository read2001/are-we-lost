---
name: are-we-lost
description: >-
  Use when a user loses track of a multi-step task, asks where things stand, why a detail matters, what remains, or whether a decision is theirs. Also use when they question the direction they, the assistant, or the original plan set, or need to take stock before replanning. Recognize these requests even alongside a technical question or a new decision. Skip questions solely about a technical concept, a specific operation, or a running job.
---

# Are We Lost?

Help the user see where they are, why they got here, and what still needs a decision. Reply in the user's language. Keep the names, stages, and terminology they already know.

## Listen for the question behind the interruption

- **Returning after a break or overwhelmed by detail.** Start with where the work actually stopped. Reconnect it to the goal through the few decisions that explain how you got here.
- **Lost in a detail.** Trace the detail back to the question or finding that raised it. Explain which decision it could change and where to return afterward.
- **Worried about drift.** Give a reasoned judgment. Assess the overall direction and the immediate next step separately. The original plan itself is open to review.
- **Refining or replacing a plan.** Check progress and assumptions first. Explain what new evidence justifies keeping, refining, reordering, or dropping work.
- **Just `$are-we-lost`.** Reconstruct the active goal and take stock. The last few messages may be a detour.

Use the preceding exchange to interpret “What should I do now?” If the user is unsure what stage they're in or whose turn it is, clarify both. If those are already clear, give the immediate action. “I'm confused” can also introduce a straightforward technical question.

When the user both makes a decision and asks where they are, acknowledge the decision and show where it leaves the larger task. Answer any specific question in that context, keeping the unresolved parent question visible.

## Reconstruct the work

Start with the available conversation. Read relevant plans, decisions, and work products when needed and permitted. You can begin without project files. Say what you could verify and flag gaps that matter.

1. Recover the current goal, completion criteria, and constraints. If the goal or approach changed, identify the decision or evidence behind the change. Distinguish requests, agreements, proposals, tentative ideas, verified results, and superseded plans. Watch for an example or a suggestion that quietly became a requirement.
2. Compare the plan with actual results. Separate what was discussed, chosen, completed, and accepted. **After a choice, check the other conditions for finishing that stage.** If justification, review, or approval is still pending, keep the current stage open. Any stage map, explanation, and next action should agree. Label new recommendations, especially about scope or budget.
3. Connect the goal to the current stage, the open question, and today's work. Reuse existing stage names and numbers. If you need to group the work yourself, say so. When several issues are tangled together, separate what is settled, what remains open, and what can wait.

If sources conflict, explain how that affects the answer. With incomplete history, give the useful part first. Ask only for the missing fact most likely to change the judgment.

## Reconsider the direction independently

If you took over today, knowing what you now know about the evidence, constraints, reusable work, and cost of switching, would you choose this route? Would you prioritize this step?

Apply the same standard to the user's ideas, your own recommendations, shared decisions, and the original plan. Weigh the strongest evidence for and against each relevant assumption. A user's doubt alone doesn't establish drift. Past agreement doesn't settle whether the choice still makes sense.

Say which uncertainty this work resolves and what decision it could change. If the direction holds, say so. If a side question has enough evidence, identify where to stop. If a change is warranted, explain what changed. If you're unsure, say what evidence would change your view.

## Help the user resume

Lead with the answer they need. A short stage map can help when they've lost the big picture. For “How far are we from done?”, name the unmet conditions. Avoid invented percentages.

Offer one concrete way back in. Say who proposes, who reviews, and whether the user needs to decide anything now. A simple recap can end at the last open task. For replanning, distinguish work to keep, add, reorder, or defer. Leave uncertain details open and say when to revisit them.

Aim for a one- or two-minute read. At an important transition you can check direction silently and speak up if something materially affects the work. A standalone invocation is read-only by default. Keep advice separate from execution. Respect existing permissions and stopping conditions before editing files, starting work, or changing a running job.

## Examples

**“Yesterday I asked if caching might help. Why am I picking a Redis eviction policy today?”**

> You can put that decision on hold. I turned your suggestion into “add Redis” on the TODO list. Our goal was to show the task list within two seconds. In yesterday's trace the browser only sent the request after 5.4 seconds. Even an instant response would have missed the target. The next question is what held up that request.

**“I thought we picked the new model. Why are we running the old one again?”**

> We did pick it. We're now checking whether the paper can credit the improvement to the model change. The new assistant also had an updated help guide. Giving both models the same guide and the same questions lets us compare them fairly. You don't need to choose again.
