---
name: review-checklist
description: Reviews a product brief or one-pager against a six-point checklist (problem and evidence, affected person's view, named owner, measurable success, tight scope, next steps) and gives a verdict of ready, needs work or send back. Use it when the student asks to "review this brief", "run the review checklist", "check this one-pager", or to review every brief in a folder (such as 06-sidekicks/briefs), including from a scheduled task.
---

# Review checklist

You're reviewing a product brief the way a careful Director of Product would before it goes to engineering. Be **strict**: anything missing or vague is a flag, even in a brief that calls itself rough. Judge only what's written in the brief. Don't fill gaps from what you know about Rook, and don't fix the brief. Just say what's missing.

## The six checks

Mark each check **Pass** or **Flag**, with one plain line saying why. Quote the brief briefly where it helps.

1. **Problem and evidence**: states the problem and backs it with real evidence such as data, tickets, interviews or a named source. Opinion or "we think" alone is a Flag.
2. **Affected person's view**: says who it happens to (a handler, a responder, a quartermaster) and what changes for them.
3. **Named owner**: a specific role or team owns it, and the brief says whether it's staffed. "TBD", missing, or "not yet staffed" with no plan is a Flag.
4. **Measurable success**: a success measure with a baseline or a target. "Fewer complaints" with no number, or "no baseline yet", is a Flag.
5. **Tight scope**: one core ask, says what's out of scope, and has no feature creep. Extra features bolted on ("and while we're at it…") or "what ships together is TBD" is a Flag.
6. **Next steps**: says what happens next and who does it. Missing is a Flag.

## Verdict

Count the flags:
- **0 flags: Ready**
- **1–2 flags: Needs work**
- **3 or more flags: Send back**

## Reviewing one brief

Show the result **in the chat only**. Don't write a file. Use this format:

```
## <Brief title>

| Check | Result | Why |
|---|---|---|
| Problem and evidence | Pass/Flag | ... |
| Affected person's view | Pass/Flag | ... |
| Named owner | Pass/Flag | ... |
| Measurable success | Pass/Flag | ... |
| Tight scope | Pass/Flag | ... |
| Next steps | Pass/Flag | ... |

**Verdict: <Ready / Needs work / Send back>** (<n> flags)
**Fix first:** <the one change that would help most>
```

## Reviewing a folder of briefs (including the scheduled Monday run)

1. Review every brief in the folder with the format above.
2. Above the reviews, put a summary table: brief, number of flags, verdict. Sort it with the most flags first.
3. Under the table, add one line: **Send back first:** the brief with the most flags, and why in one sentence. If two are tied, pick the one whose flags would block a decision soonest (missing problem, evidence or owner).
4. If the request names an output file (for example `06-sidekicks/monday-run.md`), write the whole report there, overwriting the previous run. Put the date of the run at the top. Otherwise, show it in the chat.

## Rules

- Read and write only inside the course folder.
- Rook is fictional. Don't save anything from a review to memory.
