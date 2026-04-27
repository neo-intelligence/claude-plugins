# neo-plugins

Claude Code / Cowork plugin marketplace for Neo Intelligence.

## Plugins

| Plugin | Audience | What it does |
|---|---|---|
| [`neocortex-gtm`](./plugins/neocortex-gtm) | Sales, PMM, Customer Success | Drafts launch artefacts and pre-call briefs from the GTM Operating System in Confluence. |

## Install (end users)

Inside Claude Code or Cowork:

```
/plugin marketplace add neo-intelligence/claude-plugins
/plugin install neocortex-gtm@neo-plugins
```

Or use the `/plugin` UI: **Marketplaces → Add → `neo-intelligence/claude-plugins`**, then **Discover → neocortex-gtm → Install**.

## Auto-enable for the team

Project-shared `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "neo-plugins": {
      "source": { "source": "github", "repo": "neo-intelligence/claude-plugins" }
    }
  },
  "enabledPlugins": {
    "neocortex-gtm@neo-plugins": true
  }
}
```

## Maintainer

Jono Gregory — DM on Slack for bugs or suggestions.
