# LogKonto plugin for Claude

A Claude plugin for LogKonto, invoicing and bookkeeping software for small businesses.

Status: preview. The plugin is under development and may change.

## Contents

- A connection to the LogKonto MCP server
- Five skills, written in German

| Skill | Purpose |
|---|---|
| `angebot-aus-notizen` | Turn notes into a draft quote |
| `rechnung-aus-zeiten` | Turn recorded hours and materials into a draft invoice |
| `auftrag-abrechnen` | Progress and final invoices for a job |
| `offene-posten` | Review open invoices and draft payment reminders |
| `monatsende` | Month-end review of unfinished items |

## Installation

Claude Code:

```
/plugin marketplace add yusuf57rl/logkonto-claude-plugin
/plugin install logkonto@logkonto
```

Then run `/mcp` to sign in to LogKonto.

Claude apps: add this repository under Customize > Plugins > Add marketplace, install the LogKonto plugin, and connect to LogKonto in its Connectors tab.

## How it works

Claude acts for the signed-in user with that user's permissions. It can read data, add customers and prepare drafts. Finalizing or sending a document has to be confirmed by a person in LogKonto.

## Security

See [SECURITY.md](SECURITY.md).

## License

Proprietary. See [LICENSE](LICENSE).
