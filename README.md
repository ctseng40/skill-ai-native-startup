# AI-Native Startup Coach — a Claude Code Skill

![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-d97757)
![Stages: Idea · MVP · Launch · Scale](https://img.shields.io/badge/Stages-Idea%20%C2%B7%20MVP%20%C2%B7%20Launch%20%C2%B7%20Scale-blue)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

A [Claude Code](https://claude.com/claude-code) **skill** that coaches a founder
through building a lean, AI-native startup — stage by stage. It maps whatever
you're working on to the four stages of the startup lifecycle, holds you to each
stage's exit criteria, runs the relevant exercises, and routes each task to the
right Claude surface (Chat / Cowork / Code).

It's built on Anthropic's *The Founder's Playbook: Building an AI-Native Startup*,
distilled into an interactive coaching flow.

## What it does

When you ask for help validating an idea, building an MVP, launching, or scaling,
the skill runs this loop:

1. **Locates your stage** by what you have *evidence* for — not by what you've
   built. (Idea / MVP / Launch / Scale.)
2. **Loads that stage's playbook** — its goal, exit criteria, failure modes, and
   exercises.
3. **Coaches adversarially.** The skill's governing rule: AI follows direction, so
   confirmation bias is dangerous. For any claim you're leaning on, it produces the
   skeptic's version too — Claude as a structured devil's advocate.
4. **Gates progression** on exit criteria. It won't wave you to the next stage
   until you can honestly meet the current one — it names the specific gap instead.
5. **Routes to the right surface** — Chat for quick questions, Claude Cowork for
   research/docs/automation, Claude Code for shipping software.

The recurring failure mode it guards against at every stage: **moving faster than
your understanding justifies**, because building is now so cheap. A working
prototype is never the evidence — it's a prop for getting real evidence from real
people.

## The four stages

| Stage | Guiding question | Exit when... |
|-------|------------------|--------------|
| **Idea** | Is this worth building? | Problem–solution fit: the problem is real & specific, your solution addresses the *actual* problem, and there's enough signal to justify building |
| **MVP** | What exactly should we build first? | Genuine product–market-fit signal: a specific group retains, pays, or refers |
| **Launch** | Does this business deserve to grow? | Repeatable channel-driven growth, production-ready product, ops that run without the founder as bottleneck |
| **Scale** | Has the bet become a business? | Sustainable without the founder in day-to-day: systematic growth, a defensible moat, mature governance/compliance |

## Install

Copy the skill into your Claude Code skills directory.

**Per project** (available in one repo):
```bash
mkdir -p .claude/skills
cp -r ai-native-startup .claude/skills/
```

**Personal** (available in every project):
```bash
mkdir -p ~/.claude/skills
cp -r ai-native-startup ~/.claude/skills/
```

> In this repository the skill lives at `.claude/skills/ai-native-startup/`. Copy
> that `ai-native-startup/` directory to wherever you want it installed.

Restart Claude Code (or start a new session) so it picks up the skill, then just
describe your situation — e.g. *"is my startup idea worth building?"*, *"what
should my MVP include?"*, *"am I ready to launch?"* — and the skill activates.

## How it's built

Progressive disclosure: a lean orchestrator (`SKILL.md`) that loads only the
relevant stage file at runtime, so the model isn't carrying all four stages at
once.

```
.claude/skills/ai-native-startup/
├── SKILL.md                      # orchestrator: session flow, the governing rule, cross-cutting practices
└── references/
    ├── idea-stage.md             # problem–solution fit, validation discipline
    ├── mvp-stage.md              # PMF signal, technical debt, scope, security, measurement
    ├── launch-stage.md           # repeatable growth, founder-bottleneck, compliance
    ├── scale-stage.md            # moat, GTM, workflow lock-in, enterprise-grade ops
    ├── claude-surfaces.md        # Chat vs Cowork vs Code routing
    └── principles.md             # founder-as-orchestrator, the confirmation-bias antidote, persistent context
```

## Attribution

Coaching content is derived from Anthropic's [*The Founder's Playbook: Building an
AI-Native Startup*](https://cdn.prod.website-files.com/6889473510b50328dbb70ae6/69fe2a55b93bb0732b1fe33c_The-Founders-Playbook-05062026_v3%20(1).pdf).
The source PDF is not redistributed in this repository.

## License

MIT — see [LICENSE](LICENSE). Applies to the skill files in this repo; the
underlying playbook content is Anthropic's.
