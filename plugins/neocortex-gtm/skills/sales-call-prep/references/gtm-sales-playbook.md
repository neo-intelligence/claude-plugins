# Sales Playbook

**Who this is for:** Neo's sales team. Current: 3 reps.

## Core loop

Sales sits downstream of the GTM Brief and contributes two things back:
1. **Commercial validation** — confirming pitch viability in real deals (Pre-GA + Day 30).
2. **Post-launch feedback** — objection patterns, conversion friction, deal-level behaviour (Day 30, 60, 90).

Between these checkpoints, Sales runs deals.

## Where Claude helps most

**Highest leverage: call prep.** Before a customer call, ask Claude:

- *"I've got a call with BuildCorp tomorrow. What's relevant?"*
- *"What should I emphasise when talking to a formworking company about Productivity Tracking?"*
- *"Give me the top 3 objections for {launch name} and how to handle them."*

Claude pulls from:
- Active GTM Briefs (positioning, pricing, objections)
- Product Capability Map (what's live, beta, coming soon)
- Brand voice (so anything generated sounds like Neo)

**Also useful:**
- **Post-call capture** — *"I just finished a call with X, here's what they said. Summarise the commercial signals."* (planned: `sales-deal-capture`)
- **Objection handling** — paste a specific objection, get a structured response
- **Pitch rehearsal** — ask Claude to role-play a skeptical formworking owner

## Conventions

- **Stay on-script with launches.** When a GTM Brief exists for a product, use its positioning. Don't improvise on pricing or segment.
- **Feed post-launch observations to PMM.** Patterns you notice ("three prospects this week all pushed back on the onboarding fee") are gold for the 60-day review.
- **Never promise scope Claude lists as "not for"** — check the Brief's "Who this is NOT for" section.

## Primary skills

| Skill | When to use |
|---|---|
| `sales-call-prep` | Before any customer call or demo |
| `neo-capability-lookup` | "Does Neo do X?" — accurate capability answers |
| `gtm-artefact-generate` | Generate a pitch draft from a Brief (for a specific launch) |

## Resources

- [GTM Brief Index](../../gtm/brief-index.md) — active launches and their positioning
- [Business context](../../business/CLAUDE.md) — personas, pillars, brand positioning
- [Voice patterns](../../gtm/voice-patterns.md) — how Neo talks
