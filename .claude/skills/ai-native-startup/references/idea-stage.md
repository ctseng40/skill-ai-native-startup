# Idea Stage

**Guiding question:** *Is this worth building?*

This is where the most consequential mistakes get made. The job here is research
and validation — assembling solid qualitative evidence (primarily from real human
conversations) that a real problem exists and your solution addresses it, **before**
asking Claude Code to write production code. Discipline: don't build until the
evidence justifies it.

## Goal

Research-oriented validation. Answer, roughly in order:
1. Is this problem real, specific, and frequent enough to build around?
2. Who exactly has it, and is that a market?
3. Is anyone else solving it, and how well?
4. What would a solution actually need to do — and does your idea do that?

Get *specific*. "People struggle with expense reporting" is an observation.
"Finance managers at mid-market companies spend 4+ hours/week reconciling
submissions because their tools don't integrate with their accounting software"
is a testable hypothesis.

## Exit criteria (problem–solution fit)

Ready to move to MVP only when **all three** are honestly "yes":
1. **Problem is real and specific** — you can name exactly who has it, how often,
   how severely, and what they do about it today.
2. **Solution addresses the *actual* problem** — the one validation revealed, not
   the one you assumed going in.
3. **Enough signal to justify building** — not certainty (waiting for that is its
   own failure mode), but enough that committing to an MVP is a reasoned decision,
   not an act of faith.

## Failure modes to guard against

- **Mistaking building for validating.** The biggest one. Spinning up a prototype
  is now trivial, so founders treat the prototype's existence as proof the
  hypothesis was right. It isn't. The prototype is a *prop* for conversations; the
  conversations are the evidence. (42% of startups historically failed building
  something nobody wanted — that rate climbs as building gets easier.)
- **Premature scaling.** Committing to a product path before validating it's worth
  committing to. AI will build enthusiastically around a flawed premise. Keep
  sense-making ahead of building.
- **Loss of objectivity.** Confirmation bias now comes with a research engine.
  Counter it by pointing the same tool the other way — make Claude argue *against*
  the idea.

## Exercises

Run the ones that fit; pair each with its adversarial counterpart.

- **Sharpen the hypothesis.** Work with Claude to refine the problem statement
  until it's genuinely testable (specific who/how-often/how-severe/current-
  workaround). Then ask Claude to argue *against* the idea and surface
  disconfirming evidence — failed competitors, negative market signals, structural
  obstacles. Goal: enter customer discovery already stress-tested, so interviews
  are open-ended rather than a search for confirmation.
- **Map competitors by tier** (direct, indirect, potential acquirers, adjacent
  players who could move in). Then have Claude make the *most compelling* case for
  why each tier beats you — the antidote to "competitor neglect."
- **Synthesize competitor reviews** (Claude Cowork) across key sources to find the
  top complaints existing solutions haven't solved. If your hypothesis addresses
  them, that's strong signal; if not, worth knowing.
- **Market sizing.** Build TAM/SAM/SOM from public data and pressure-test the
  assumptions. Is the market expanding, consolidating, or mature? Who holds budget
  vs. who influences the decision?
- **Trend check.** Ask Claude to name three external trends (regulatory,
  technological, demographic) that could move your market in ~2 years, and whether
  each is a tailwind or headwind for *your* hypothesis.
- **Design customer discovery.** Define a precise target profile (titles, company
  types, seniority) over a long contact list. Build the interview framework with
  Claude — questions that surface what people *actually do* ("tell me about the
  last time you dealt with this") not what they'd hypothetically do ("would you use
  this?"). Have Claude flag leading/future-facing/too-broad questions and design
  follow-up probes. Different personas get different question sets.
- **Post-interview synthesis.** After every ~5 interviews, have Claude Cowork
  produce two lists: evidence supporting the hypothesis and evidence challenging
  it. If the support list is much longer, ask whether that reflects the data or
  what you hoped to find.
- **Automate outreach** (Claude Cowork): build a prospect list from the target
  profile, draft personalized outreach, connect Gmail/Calendar via MCP to schedule
  and follow up, maintain a tracking sheet.
- **Design the final solution concept.** Have Claude identify the three assumptions
  the design leans on hardest, what must be true for each to hold, and the
  consequence if any fails.
- **Build a lightweight prototype with Claude Code — last, not first.** Only after
  the hypothesis is validated and the concept stress-tested. Build *only* the single
  core interaction, put it in front of five people from the validated target
  profile, and let their reactions decide whether to keep building or go back to
  the drawing board.

## Surface routing for this stage

Chat for quick brainstorms/sanity checks; **Claude Cowork** for the heavy
research, review synthesis, market models, and outreach automation; **Claude Code**
only at the very end for the lightweight prototype.
