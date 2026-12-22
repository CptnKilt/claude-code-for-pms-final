# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification. Everything in it is a fictional teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## Working context

### Who I am and what I'm working on
- I'm the new PM for **Rook Dispatch**. I took over from Priya Raghunathan,
  who left on 21 Aug 2026 with no handover overlap.
- My current goal: by the end of my first two weeks, give Helen a
  **recommendation deck on Release 4.2**. Marcus and Wen review it first.
- My plan is in `01-origin-story/onboarding-plan.md`. It's a 10-day
  checklist, written as if from day one, and it's for me only.

### How I like to work
- Interview me before building plans or documents. Don't just build from
  what's in the repo.
- Treat every view as something to test, including Priya's, the team's and
  my own early numbers.
- Get the customer view from Nadia's tickets and Sofia's interviews. I'm not
  contacting handlers directly for now.
- Keep my work as files in this folder. Don't publish it anywhere.

### Sources
- **Rook wiki** (rook-wiki connector):
  - About Rook, Rook Dispatch, Rook Supply, Glossary, Team directory
  - Releases (4.0, 4.1, 4.2): the 4.2 page has the team's comments
  - Q3 roadmap
  - Product briefs (4)
  - Research → Customer interviews (4, September)
- **Rook database** (rook-database connector):
  - `pings`, `callouts`, `support_tickets`, `responders`, `handlers`,
    `travel_times`
  - Data runs 29 Jun to 6–7 Sep 2026.
  - `support_tickets` has no theme column. Sort tickets into themes by
    subject line.
- **Files:**
  - `00-rook/company/notes/handoff-from-priya.docx`
  - `00-rook/code/dispatch-routing/` (README, CHANGELOG, `config.py` and
    others)

### People
Wiki comments and briefs refer to people by role. Here's who each role is:

| Role | Name | Notes |
|---|---|---|
| Director of Product | Helen Achebe | My manager. Owns roadmap and commitments |
| Engineering manager | Marcus Oyelaran | Runs Dispatch engineering |
| Staff engineer | Wen Li | Built the ranking. Away 14–24 Aug |
| Support lead | Nadia Hoffmann | Owns the tickets |
| Product designer | Sofia Marino | Console and phone app. Ran the September interviews |
| Data analyst | Ravi Menon | Official weekly acceptance numbers |

### Key facts
- **4.2 shipped 12 Aug 2026:**
  - proximity weighted up in the ranking (the code changelog adds: recent
    acceptance weighted down)
  - ping wait cut from 90 to 60 seconds
  - console filters stay set between sessions
  - three bug fixes
- **Acceptance rate** = pings taken ÷ all pings (taken, turned down or
  missed). It's the headline metric.
- **Q3 roadmap** (last reviewed 30 Jun; Priya still listed as owner):
  - Availability Confidence: committed for 4.2 but not shipped. Status
    unclear.
  - Requisition approval chains (Supply): committed for 4.3.
  - Handler phone app, Shared cover between responders: exploring for Q4.

### What I've found so far (my own numbers, not yet checked against Ravi's)
- **Weekly acceptance:** 75–78% before 4.2, 54% in release week, 73% by the
  week of 31 Aug. Missed pings went from 2–6 a week to 21–38.
- **Tickets:** about 8 a week before 4.2, 21–32 a week after. About two
  thirds are "phone never goes off" and one third "gone before I could
  answer."
- **Pings per responder:**
  - Farlight, Meteor Mite, Vesper and The Undertow: down about 70%
  - Corporal Ashgrove and Halfmoon: down about 20%
  - most others: up 16–43%

### Open questions
- Marcus's question to Wen (14 Aug), still unanswered: was the ranking
  change meant to apply to responders who've been turning jobs down?
- Is August really a seasonal dip? There's no data from previous years yet.
- Is Availability Confidence still committed?
- There's no written description of how routing works. Priya asked me to
  write one.
- The comments on the 4.2 wiki page were the most useful history so far.
  Other pages may have comment threads too.
- Two of the four responders who went quiet have handlers in Sofia's
  September interviews: Vesper (Aunt Dot) and Meteor Mite (Kip). I
  haven't read the interviews yet.
- Meteor Mite and Vesper lost as many pings as Farlight and The Undertow,
  but didn't come up in the "phone never goes off" ticket subjects.
- Product briefs: the Routing Override Audit Log shipped in 4.0 and Bulk
  Callout in 4.1. The Requisition Approval Chains brief adds four extra
  features to its core ask, and what ships together is still TBD.
- Halloran appears in the interviews and briefs but isn't in the Team
  directory.
- Module 2: I've now read the four interviews. Three of the four handlers
  say pings move on before their responder can answer. Dot (Vesper) and
  Kip (Meteor Mite) describe quiet stretches, and Kip says The Gale is
  overloaded. Nobody names 4.2.
- Vesper, Meteor Mite, The Gale and Sgt. Bulwark have no support tickets at
  all. Of the four handlers interviewed, only Ambrose filed one.
- Routing code: a missed ping costs −0.12, the same as a decline (taking
  one earns +0.08). The score runs 0 to 1 and never recovers on its own.
  My rebuilt scores (assuming 0.5 on 29 Jun) put Farlight, The Undertow,
  Vesper and Meteor Mite at zero by 27 Aug–5 Sep. The other 12 recover to
  about 0.9.
- Unexplained: Corporal Ashgrove and Halfmoon lost about 20% of their pings
  despite full scores.
- Module 2 files:
  - `02-super-hearing/interviews-executive-overview.md`
  - `02-super-hearing/acceptance-score-spiral.html`
  - `02-super-hearing/4.2-one-pager.md`: for the team, with three ranked
    hypotheses: misses count as a "no," the ping wait is too short, and
    travel time has too much weight.
- Module 3, the main finding: missed pings are the driving force.
  - Before 4.2, all 16 responders missed 5% of pings or fewer.
  - In the first week after, Farlight (57%), The Undertow (55%), Meteor
    Mite (50%) and Vesper (40%) missed about half; the others missed
    8–33%.
  - The four didn't turn down more pings than before.
  - Rebuilt scores: all 16 were between 0.80 and 1.00 on 11 Aug; the four
    were at 0.00 by 6 Sep.
- Not proven: that these four usually answer between 60 and 90 seconds.
  The database has no answer-time data, so Wen or the phone app's logs
  would need to confirm it.
- Travel times: the system estimates about 32–38 minutes for Vesper,
  The Gale and Sgt. Falkirk (all three can fly), but the real time is about
  5–6 minutes. For everyone else the estimate is within about a minute.
  This doesn't line up with who went quiet.
- My two-sentence pitch, the "people" version: since 4.2, four responders
  have gone almost silent, losing about 70% of their pings, while others
  are overloaded with up to 43% more. Handlers in both the tickets and the
  interviews say pings vanish before responders can answer, and nobody can
  see why.
- Module 3 file: `03-rewind/responder-profiles.html`. It's an interactive
  overview and per-responder profile covering:
  - all seven measures
  - missed-ping share
  - the rebuilt score before and after 4.2

  The charts need an internet connection to draw.
- The responder I picked: Vesper
- Module 4, the ranking weights before → after 4.2:
  - travel time 0.45 → 0.60
  - recent acceptance 0.40 → 0.25
  - capability match 0.15, unchanged

  Travel time scores 0 at 45 minutes or more, based on the system's
  estimate. Because a miss costs 0.12 and a yes earns 0.08, a responder who
  takes fewer than 60% of their pings loses score over time.
- In history.py, a 2019 note asks whether the score should drift back
  toward 0.5 over time. It ends "Leaving it as-is for now." It was never
  revisited when 4.2 made misses far more common.
- My answer to Marcus: it wasn't a decision, it fell out that way. The code
  can't tell a missed ping from a "no," and nothing in the release notes,
  roadmap or Priya's handover shows anyone deciding it. Wen should confirm.
- My verdict on the code: it's a one-way trap. The trap was there before
  4.2; the 60-second wait set it off by making misses common.
- With travel time now 60% of the ranking, the system's wrong estimates
  for the three responders who can fly (about 30 minutes too long) count
  for more.
- Module 5: Helen asked for a rough, clickable one-pager of what we'd
  build instead, from the affected person's view, before any code change.
  Files: `05-super-speed/brief.md` and `05-super-speed/prototype.html`
  (5 steps, Today vs Proposed toggle).
- The brief is written from Aunt Dot's point of view (Vesper's handler).
  Vesper went from about 14 pings a week before 4.2 to 1 by the week of
  31 Aug.
- The proposed fix: a miss costs less than a "no" (for example half), and
  scores drift back toward 0.5. Dot also gets a "why fewer pings" message,
  a taken/turned down/missed split, a recovery estimate, an early alert,
  and a countdown on every ping.
- The brief leaves out travel-time estimates and the ping wait length.
  Overloaded responders are treated as a side effect to measure.
  Availability Confidence is noted as related but not included.
- Success measures: no score at zero for more than a week, ping counts
  rebalance, acceptance back to 75% or more. The exact penalty and
  recovery values are for Wen; the prototype's recovery curve is
  illustrative.
- Module 6: the review-checklist skill (`.claude/skills/review-checklist/`)
  runs six strict checks: problem and evidence, affected person's view,
  named owner, measurable success, tight scope, next steps. Verdict: 0
  flags = ready, 1–2 = needs work, 3+ = send back.
- On my Module 5 brief it flagged three: no owner for the build, six
  builds bundled in one ask, no next steps. Its evidence and user view
  passed.
- Preview of the four product briefs (run in chat, not yet scheduled):
  Bulk Callout, Handler Phone App and Requisition Approval Chains each got
  3 flags; Routing Override Audit Log got 1 (no success measure).
- I'd send back Requisition Approval Chains first: it's committed for 4.3
  but its scope ballooned and what ships together is TBD. The skill can't
  see the roadmap, so that tie-break was my call.
- The Monday run is set up as the app's scheduled task "Rook: Monday brief
  review" (Mondays 9am, Auto mode). It overwrites
  `06-sidekicks/monday-run.md` and doesn't save to GitHub on its own.
- Its first run (22 Dec) matched the preview: 3/3/3/1 flags. The skill's
  own tie-break picks Bulk Callout (no owner at all). My Requisition
  Approval Chains call adds the 4.3 commitment, which the skill can't see.
- `final-presentation.html` (top of the folder) is "The Case of the
  Vanishing Pings": a 13-scene, about 2-minute auto-playing hype video in a
  comic-book plus delivery-order-tracker style, with generated sound
  effects. It ends with the ask to Helen and a credits roll of what I
  learned.
- The prototype is built into the presentation (scene 10 pauses so I can
  click through it live). If `prototype.html` changes, that copy needs
  refreshing.
