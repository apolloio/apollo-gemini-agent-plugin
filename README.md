# Apollo.io plugin for Gemini agent

Skills that let Gemini agent prospect, enrich leads, load outreach sequences, and query sales analytics with Apollo.io through the hosted Apollo MCP server (`https://mcp.apollo.io/mcp`).

## Layout

```
plugin.json              plugin manifest
LICENSE.txt              MIT
skills/<name>/SKILL.md   one folder per skill
```

## Skills

| Skill | What it does |
|-------|--------------|
| `onboarding` | Connect and verify Apollo MCP with OAuth, then route to the right skill. Read-only. |
| `prospect` | Find and rank prospects from an ideal customer profile, with staged approvals. |
| `enrich-lead` | Resolve and enrich one lead, with staged approvals before credits are spent. |
| `sequence-load` | Prepare and load contacts into a sequence, one approval per stage. |
| `analytics` | Answer read-only sales analytics questions. |
| `gtm-strategist` | Turn a sales or pipeline goal into an executable GTM play. |

## Source of truth

The skills are maintained in [apolloio/apollo-mcp-plugin](https://github.com/apolloio/apollo-mcp-plugin). A daily workflow (`.github/workflows/sync-skills.yml`) copies `skills/` and the plugin version from its `main` branch and opens a pull request here when something changed. Open skill changes there, not here.

## Security

Report vulnerabilities as described in the [security policy](SECURITY.md).

## License

MIT, see [LICENSE.txt](LICENSE.txt).
