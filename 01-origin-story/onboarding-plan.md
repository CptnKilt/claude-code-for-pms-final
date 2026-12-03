# Onboarding plan: PM, Rook Dispatch

My plan for my first two weeks · Day one · Full time on 4.2

## The goal

By day 10, give Helen a **recommendation on what to do about Release 4.2**,
as a short deck. The recommendation should be backed by evidence and checked
by Marcus and Wen first. Helen makes the decision.

## Ground rules

- **Treat every view as something to test.** That includes Priya's (mostly
  seasonal, don't revert), the team's, and my own early numbers.
- **Look at the data and talk to people in parallel every day.** What I hear
  goes back into the data, and what the data shows goes back to people.
- **Use internal sources for the customer view:** Nadia's tickets and Sofia's
  September interviews. I'm not calling handlers directly in these two weeks.
- **Keep four groups in mind:**
  - quiet responders
  - handlers
  - incident coverage
  - the team and leadership
- **Check my own work.** I've already run some numbers. Each day below says
  what I expect to see, and I check whether the real source agrees.

## The questions the deck has to answer

1. What happened to acceptance, pings and tickets after 4.2, measured the
   official way?
2. How much of it is seasonal (Priya's view), and how do we know?
3. What did each 4.2 change do on its own, the ranking change and the
   90 → 60 second ping wait?
4. Why did some responders go quiet while most got more pings?
5. Was the ranking change meant to apply to responders who've been turning
   jobs down? (Marcus's question, 14 Aug, never answered.)
6. What are the options (keep, adjust, roll back in part or in full), and
   what does each one mean for responders, handlers and coverage?
7. Where does Availability Confidence stand? (Committed for 4.2, not shipped.)

---

## Week 1: Get the facts and hear the people

### Day 1: Get oriented
- [ ] Read About Rook, the Rook Dispatch one-pager and the Glossary.
- [ ] Read Priya's handover note.
- [ ] Read the 4.2 release page, including every comment. Use the Team
      directory to match roles to names.
- [ ] Read Security Policy 4.1. Rule: never try to work out who a responder
      is.
- [ ] Book 1:1s for days 2–4 with Helen, Marcus, Wen, Nadia, Ravi and Sofia.
- [ ] Write down my starting hypotheses, kept separate from the evidence.

### Day 2: Expectations and the official numbers
- [ ] **Helen:**
  - What does she expect from me?
  - How does she want 4.2 handled?
  - Agree the day-10 deck slot.
  - Ask whether Availability Confidence is still committed.
- [ ] **Ravi:**
  - Get the official weekly acceptance rate and how it's calculated.
  - Ask whether there's data from previous Augusts.
- [ ] **Data:** pull weekly acceptance from the `pings` table myself.
  - *Expect:* 75–78% in July, about 54% in release week, back to about 73%
    by 31 Aug. Missed pings up from 2–6 a week to 20–38.
- [ ] Compare my numbers with Ravi's and note any differences.

### Day 3: Support and the customer voice
- [ ] **Nadia:**
  - Go through her ticket breakdown.
  - Agree a standing 15 minutes a week.
- [ ] **With Nadia:** agree a short message to affected handlers. It says we
      know about the issue and are looking into it. It doesn't promise a fix.
      Nadia sends it from support.
- [ ] **Data:** group the `support_tickets` by week and theme.
  - *Expect:* about 8 a week before 4.2, 21–32 a week after.
  - *Expect:* about two thirds "phone never goes off" and one third "gone
    before I could answer."
- [ ] Read the four September interviews (Aunt Dot, Kip, Mr. Ambrose,
      Halloran).
- [ ] **Sofia:** what did she hear that isn't written down?

### Day 4: How routing works
- [ ] Before meeting Wen, read the routing code README, the changelog and
      `config.py`.
- [ ] **Wen:**
  - Have her walk me through how a responder gets ranked.
  - Ask Marcus's 14 Aug question directly.
- [ ] **Marcus:**
  - His view of 4.2.
  - How changes to the routing settings get made and shipped.
  - How fast a change could go out if we needed one.
- [ ] Start a rough written description of "how Dispatch decides who gets
      pinged."

### Day 5: Who was affected
- [ ] **Data:** pings per responder before and after 4.2, per week.
  - *Expect:* Farlight, Meteor Mite, Vesper and The Undertow down about 70%.
  - *Expect:* Corporal Ashgrove and Halfmoon down about 20%.
  - *Expect:* most others up.
- [ ] **Data:** test the seasonality view.
  - Did callout volume (the `callouts` table) fall in August?
  - Did prior years dip? (If Ravi has the data.)
- [ ] **Data:** look at the `travel_times` table, since proximity now counts
      for more.
- [ ] End-of-week write-up, one page: what I know, what I don't, and which
      hypotheses still stand.
- [ ] Send Helen a short update.

## Week 2: Make sense of it and recommend

### Day 6: Separate the two changes
- [ ] **Data:** split the effect of the ping wait cut from the effect of the
      ranking change. Do missed pings and quiet responders follow different
      patterns?
- [ ] **Data:** coverage. Did any incidents go without a responder, or take
      longer to fill?
- [ ] Take what I've found back to Wen to check I'm reading the routing
      correctly.

### Day 7: Options
- [ ] List the options. For each, note who benefits, who loses, the risks,
      and how quickly it could ship.
  - Keep 4.2 as it is.
  - Adjust the ranking.
  - Adjust the ping wait.
  - Roll back part of 4.2.
  - Roll back all of it.
- [ ] Remember why the ranking change was made: responders with wide
      territories were being passed over.
- [ ] Sanity-check the options with Marcus: is each one feasible, and what
      would it cost?
- [ ] Check in with Nadia: is ticket volume changing?

### Day 8: Draft the deck
- [ ] Build a short deck: the problem, the evidence, the options, my
      recommendation, and what we'd measure after.
- [ ] Send it to Marcus and Wen for review.

### Day 9: Review and tighten
- [ ] Go through Marcus's and Wen's comments. Fix anything wrong and
      strengthen anything weak.
- [ ] Preview the headline with Helen so day 10 has no surprises.
- [ ] Finish the written description of routing and ask Wen to review it.

### Day 10: Recommend
- [ ] Present the deck to Helen.
- [ ] Agree the decision and the next steps, and who owns each.
- [ ] Agree with Nadia what we tell handlers next.
- [ ] Note what's still open, including Availability Confidence and the rest
      of the Q3 roadmap, for the next phase.

---

## Done when

- [ ] Helen has a recommendation deck that Marcus and Wen have checked.
- [ ] Each of the seven questions above has an answer or a clear "we don't
      know yet."
- [ ] Affected handlers have heard from us.
- [ ] A draft description of how routing works exists, with Wen reviewing it.
- [ ] Regular check-ins are booked with Nadia, Ravi, Helen and Marcus.
