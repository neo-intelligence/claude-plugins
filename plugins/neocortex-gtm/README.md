# Neocortex GTM

Neo's GTM skills as a Cowork plugin. Gives Sales, PMM and Customer Success a small set of
Claude-powered actions that read from the GTM Operating System (Briefs, Capability Map,
voice patterns) and produce **drafts** for human review.

**Audience:** Internal use at Neo Intelligence only.
**Maintainer:** Jono Gregory (Product / Design).
**Rollout hub:** see the `Neocortex` space in Confluence.

## What's inside

| Skill | What you say | What you get |
|---|---|---|
| `/gtm-artefact-generate` | "Draft the release notes for Productivity Tracking for a Site Supervisor." | First-draft artefact in Neo voice, sourced from the Brief. |
| `/sales-call-prep` | "Prep me for my call with Kapitol Group tomorrow — Productivity Tracking demo." | 1-page pre-call brief. |
| `/neo-capability-lookup` | "Is line-item invoicing a feature or a gap?" | Straight answer in plain business language, cited. |

## Prerequisites

Before the plugin will work end-to-end, each user needs:

1. **Cowork** installed and signed in with their Neo Claude account.
2. **Atlassian MCP connected** inside Cowork. The skills read GTM Briefs and the Capability
   Map from `neointelligence.atlassian.net` — without this connection, any skill that needs
   a Confluence page will stop and ask you to connect it.
3. The Neocortex plugin installed (this file).

Full setup instructions for Windows and Mac are on the Confluence hub.

## What it will NOT do

Three hard rules baked into every skill:

1. **Never invent positioning or pricing.** If the Brief doesn't say it, the skill won't.
2. **Never skip the Brief.** Thin Brief → skill stops and tells you what's missing.
3. **Never mix commercial strategy into customer-facing output.** Revenue, cost-to-serve,
   win/loss — stripped.

All output is a **draft**. The artefact owner (PMM, Sales lead, CS lead) reviews and
edits before anything goes to a customer or external channel.

## Reversibility

Two independent off-switches:

- **Per user:** uninstall the plugin in Cowork — you're back to vanilla Cowork/Claude.
- **Org-wide:** Jono can unpublish the plugin from the Neo marketplace.

No customer data is read by this plugin. It only reads our own Confluence content.

## Feedback

Bugs, suggestions, or "this output was wrong" → DM Jono on Slack.
