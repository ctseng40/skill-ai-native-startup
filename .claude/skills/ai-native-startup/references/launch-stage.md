# Launch Stage

**Guiding question:** *Does this business deserve to grow?*

If MVP proved the *product* deserves to exist, Launch proves the *business*
deserves to grow. Turn early traction into a repeatable, sustainable growth
engine; harden the infrastructure underneath the product; and build an actual
company around it. The founder stops trying to personally hold every thread.

All three Claude surfaces are now in full use and feed each other: Claude Code
builds the product, Claude Cowork builds the company around it, and Claude
operationalizes the knowledge — a small team running like one *n*× its size.

## Exit criteria (all three)

1. **Growth is repeatable and channel-driven.** Not just retaining users —
   acquiring them predictably through specific channels with understood unit
   economics. You know and can defend CAC, LTV, and payback period.
2. **The product handles production workloads.** Infrastructure hardened, security
   and compliance in order, reliability holds under real production conditions
   (not just the ones you tested for).
3. **Operations run without founder bottlenecks.** Processes and automation exist.
   You're no longer personally handling support, triage, sprint planning, or
   reporting.

## Failure modes to guard against

- **Technical debt comes due.** The speed-built MVP codebase now meets production
  traffic, new features, and growing complexity, and the shortcuts surface. Debt
  accrues interest — the longer unaddressed, the more expensive. Remedy:
  systematic architectural audit → targeted refactoring → expanded test coverage.
- **The founder becomes the bottleneck.** Being in every loop was an asset at MVP;
  at Launch it's the constraint. Rarely a clear moment — easy to miss and stay in
  builder mode while the org stalls. Telltale signs: hour-long decisions now take a
  week, support piles up because only you know the answer, tasks happen only when
  you remember them.
- **Security & compliance no longer deferrable.** Theoretical risks at MVP become
  real exposure with real users and real data. Compliance requirements that didn't
  apply to a prototype apply the moment you handle customer data, process payments,
  or sell into regulated industries. Review *before* scale arrives; treat findings
  as required remediation, not suggestions.
- **Expansion before you're ready.** New markets/funding look like growth but can
  be where PMF goes to die — new markets bring new behaviors, compliance, payment
  infra, and expectations your product wasn't built for, and you risk neglecting
  the original base while chasing an unproven one.

## Exercises

- **Remediate technical debt.** Have Claude Code run a full architectural audit:
  where the codebase is brittle, which shortcuts get expensive, where test coverage
  is thin. Feed findings to Claude to triage and sequence across sprints (fix
  before next release / can wait a sprint / acceptable ongoing debt). Document the
  MVP-era decisions that only lived in your head into `CLAUDE.md` now.
- **Build the systems that replace founder attention.** Use Claude Cowork to audit
  your operational load — every recurring task, every decision landing on your
  desk, every workflow that only happens because you remember it. Categorize:
  automate entirely / needs a human but not you / genuinely needs founder judgment.
  Then design the workflow logic for automation candidates (trigger, decision
  rules, output, destination).
- **Make security & compliance a product workstream.** Use Claude Code to surface
  code-level issues common in SOC 2 / GDPR / HIPAA and whatever your market
  requires (vulnerabilities *and* compliance gaps). Feed to Claude to prioritize
  remediation and design the controls, audit logging, and access management
  enterprise buyers ask for before signing. Build it into the dev cycle as ongoing
  maintenance, not a one-time project. (AI scans aid but don't replace qualified
  compliance review.)
- **Stand up the product-management OS you've been skipping.** With Claude, design:
  a defined sprint cadence, a minimum spec template (what a spec must include
  before Claude Code touches a feature), a bug-triage decision tree, and a weekly
  metrics brief pulling from your real data sources. Then have Claude Cowork
  implement and *run* the recurring pieces — scheduling ceremonies, routing bugs,
  compiling metrics — on schedule, without you.

## Surface routing for this stage

**Claude Code** audits/hardens/refactors the codebase and runs security scans;
**Claude** triages, sequences, and designs processes & controls; **Claude Cowork**
runs the operational layer (scheduling, routing, reporting, feedback loop).
