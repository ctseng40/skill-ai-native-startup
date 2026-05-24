# MVP Stage

**Guiding question:** *What exactly should we build first?*

Still an evidence-gathering exercise — but now you're gathering evidence about the
**solution**, not the problem: does a real, identifiable group find it valuable
enough to use it, return to it, pay for it, and/or tell others? AI's role shifts
from research partner to construction crew.

## Goals

1. Translate the validated problem into the **smallest, most focused** working
   product that puts a real solution in front of real users and generates real
   PMF evidence — not the full roadmap.
2. **Move fast without accruing compounding technical debt.** How you build now
   determines what's possible later.
3. **Invest in persistent context from day one.** The codebase is something you
   collaborate with AI on session after session, so legibility is foundational.
   Skip specs / architectural decisions / `CLAUDE.md` and you hit a wall where
   every session re-explains the codebase and AI changes drift from intent.

## Exit criteria (product–market fit signal)

Genuine evidence that a specific, identifiable group finds the product valuable
enough to **return** to it (retention), **pay** for it (revenue), or **tell
others** (referral). No single data point confirms PMF — it's a pattern that has
to hold across multiple iteration cycles. Useful litmus tests:
- **Sean Ellis test:** ask active users "how would you feel if you could no longer
  use this?" — >40% "very disappointed" is a meaningful PMF indicator.
- **Effort test:** pre-PMF, retention needs constant founder intervention
  (outreach, incentives, heroics). Post-PMF, the product pulls instead of you
  pushing. That shift in effort is one of the clearest signals.

## Failure modes to guard against

- **Agentic technical debt.** AI removes the bottlenecks that controlled what
  reached production, so speed is guaranteed — but without written specs and
  architectural constraints the AI can read, every session re-derives foundational
  decisions and they drift. The result is a codebase with no coherent mental model.
  Surfaces late. (Some debt is fine at MVP *if* consciously managed before scaling.)
- **False product-market fit.** Early numbers can be impressive and meaningless.
  Launch energy comes from ephemeral forces (founder's friends, investor's
  portfolio contacts, a Hacker News spike) that don't predict week 6 or 12.
- **Zero-friction scope creep.** Each addition is individually defensible and cheap
  to build, so scope sprawls past its boundaries without a conscious decision.
- **Insecure by inexperience.** AI generates code that *works*, not code that's
  *secure*. Vulnerabilities are invisible until exploited — no natural feedback
  loop warns a first-time founder. Real MVP = real data, real exposure, real
  consequences.

## Exercises

- **Define architecture before building.** In Claude (not Code), describe what
  you're building, who it serves, and realistic 6-month scale. Have it define the
  architectural principles, dependencies to avoid, and tradeoffs you're consciously
  accepting. **Save this as `CLAUDE.md`** — the first build artifact and persistent
  project memory every later session depends on.
- **Define and enforce scope.** Create a scope doc: what the MVP does, what it
  deliberately does *not* do, and the **feature-amendment criteria** — what
  specific user evidence would justify adding something. This moves new ideas from
  "should we build this?" to "have a critical mass of users told us they can't get
  value without it?" Use Claude to pressure-test each new idea: real signal or
  founder enthusiasm dressed up as product thinking?
- **Build with Claude Code as execution, not ideation.** Each session executes
  decisions already made. Start each session by (1) revisiting the scope doc and
  (2) loading `CLAUDE.md`; end it by logging what was built, what was decided, and
  what assumptions were introduced. Aim for a codebase whose structure you can
  *explain*. Five minutes of per-session documentation is cheap insurance against
  drift.
- **Security review before any user touches it.** Run core code through Claude with
  a specific brief: authentication & session handling, data exposure in API
  responses, input validation & injection risk, dependencies with known vulns.
  Human-review anything touching auth, secrets, or data handling. (Claude Code
  Security can scan and suggest patches — check current availability.)
- **Build the measurement framework *before* launch.** Founders who mistake early
  traction for PMF are the ones who started tracking after launch, with metrics
  chosen to confirm. Set retention benchmarks, activation criteria, Day-7 and
  Day-30 targets *first*. Define what a false positive looks like for your product
  (signups without activation, revenue without retention, enthusiasm without repeat
  use). When data arrives, have Claude make the skeptic's case against your traction.
- **Run the feedback loop** (Claude Cowork): outreach to early users, schedule
  feedback sessions, structured intake for bugs/requests, weekly synthesis. Keep a
  human in the loop for nuanced feedback ("this is great but I wish it could
  also...") — review the synthesis yourself first, then ask Claude to catch what
  you missed.
- **Pivot when the evidence demands it.** If 3+ iteration cycles show no meaningful
  movement toward PMF benchmarks, feed Claude your retention data, user feedback,
  and original hypothesis and ask: (a) is a segment responding differently than the
  rest? (b) is the gap a positioning problem or a product problem? (c) what would
  have to be true for the current product to find PMF, and is that realistic? Let
  the answers decide: adjust value prop, pivot to a different segment, or return to
  the Idea stage. Not arriving at PMF isn't failure — it's the stage working.

## Surface routing for this stage

**Claude** to define architecture/scope/metrics; **Claude Code** to build, test,
secure, and iterate the codebase; **Claude Cowork** to run the feedback and
discovery logistics.
