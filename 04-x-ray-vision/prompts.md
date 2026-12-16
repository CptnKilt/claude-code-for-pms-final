# 04 · X-Ray Vision: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly.

Last session you checked what people said against the pings.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, your main findings from the
code: your group's theory for what is happening to responders, your
answer to Marcus, and your verdict on what the code does to responders.
It then saves your work to GitHub.

---

### 1.

summarize what the routing code does

### 2.

What would be your answer for Lab A

### 3.

What is the question that Marcus asked

### 4.

What would be your answer for Lab B

### 5.

What would be your answer for Lab C

---

## What I found

**Lab A, the code:** Our theory for what is happening to responders is slow responders get stuck, because misses count as no and the code does not allow for the score to recover on its own.

**Lab B, Marcus's question:** Our answer to Marcus is it wasn't a decision, it fell out that way, because the code treats a missed ping the same as a "no," so slow responders were punished as if they'd refused.

**Lab C, how the code scores responders:** Our verdict on what the code does to responders is that it creates a one-way trap: it's easy to fall to the bottom of the ranking and nearly impossible to climb back, while the work piles onto whoever stays on top, because a miss costs more than a yes earns, the score never recovers on its own, and a low score means fewer chances to earn it back.
