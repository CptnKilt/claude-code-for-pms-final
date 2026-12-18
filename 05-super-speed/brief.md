# Brief: Slow isn't "no"

**For:** Helen Achebe · **Reviewers:** Marcus Oyelaran, Wen Li · **Status:** proposal, before any code change
**Prototype:** `prototype.html` (click through Aunt Dot's view, today vs. proposed)

---

## Who it happens to

**Aunt Dot** is Vesper's handler. Vesper flies, works from upstairs and answers slower than most.
Before 4.2 Vesper got about **14 pings a week** and took most of them. By the week of 31 Aug Vesper got **one**.
Dot's words in the September interview: the phone "just sits there." She wants to be told herself when something's wrong. She has never filed a ticket.

## What Dot sees today

- A ping arrives. Nothing shows how long Vesper has to answer. Since 4.2 that's 60 seconds, down from 90.
- When Vesper doesn't answer in time, the ping moves on. The system records that miss the same way as a "no."
- Each miss lowers Vesper's score by 0.12; each yes raises it by 0.08. Vesper's score went from about 0.9 on 11 Aug to **0 by 6 Sep**.
- At zero, Vesper drops to the bottom of the list and gets almost no pings, so there's no way to earn the score back. The score never drifts back up on its own.
- Nothing on Dot's console says any of this. The pings just stop.

## What we'd build instead

1. **A miss isn't a "no."** Record a missed ping separately and give it a smaller penalty than a decline, for example half. Being slow is not the same as refusing, but repeated misses should still count. Wen picks the exact value.
2. **Scores recover.** A score drifts back toward neutral (0.5) over time, so nobody is stuck at zero. This answers Wen's 2019 note ("Leaving it as-is for now").
3. **Show Dot why.** Her console shows Vesper's recent pings split into taken, turned down and missed, with a plain line such as *"Vesper missed 4 of the last 6 pings, so Vesper is being offered fewer."*
4. **Show the way back.** Show where Vesper's score stands and that it's climbing, with an estimate of when Vesper is back to normal.
5. **Tell Dot early.** Notify her when Vesper's pings drop sharply, so she doesn't find out from the silence.
6. **A countdown on every ping.** Responders and handlers see how long is left to answer.

## What it fixes, and what it leaves out

- **Fixes:** slow responders being treated as refusing and trapped at zero (Vesper, Meteor Mite, Farlight, The Undertow), and handlers not being able to see why.
- **Overloaded responders** (The Gale and others, up to 43% more pings): we expect their load to rebalance as the quiet four recover. We'll measure that but won't build anything for it yet.
- **Leaves out:**
  - Travel-time estimates. The three flyers' estimates are about 30 minutes too long, but that doesn't line up with who went quiet.
  - The length of the ping wait. Deciding between 60 and 90 seconds needs answer-time data we don't have.
- **Related, not included:** Availability Confidence, committed for 4.2 and never shipped. Helen should confirm its status.

## How we'll know it worked

- No responder's score stays at zero for more than a set time (proposed: one week).
- The quiet four get back near their pre-4.2 ping counts, and overloaded responders come down.
- Acceptance returns to **75% or higher**, the pre-4.2 range.

## Open questions

- **Wen:** what values should the miss penalty and the recovery rate have? And can the phone app's logs show whether these four answer between 60 and 90 seconds?
- **Marcus:** was the ranking change meant to apply to responders who turn jobs down? So far it looks like nobody decided it; it just fell out that way.
- **Helen:** is Availability Confidence still committed?
