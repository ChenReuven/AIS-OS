# Connections

Registry of every system your AIOS can reach. Filled by `/onboard` from Q4-Q7 answers; expanded over time as you wire new tools. `/audit` checks this file for domain coverage and freshness.

| # | Domain | Tool | Mechanism | Auth | Last checked |
|---|---|---|---|---|---|
| 1 | Revenue / Financials | Lemon Squeezy, Bank transfers | not yet connected | — | — |
| 2 | Customer interactions | Gmail, LinkedIn, WhatsApp | not yet connected | — | — |
| 3 | Calendar | Google Calendar | not yet connected | — | — |
| 4 | Communication | Gmail, LinkedIn, Twitter/X, Facebook, WhatsApp | not yet connected | — | — |
| 5 | Project / task tracking | Todoist, Trello | `td` CLI ([@doist/todoist-cli](https://github.com/Doist/todoist-cli)) + Cursor skill at `~/.cursor/skills/todoist-cli/` | OAuth via `td auth login` → macOS Keychain (chen.rvn@gmail.com) | 2026-06-22 |
| 6 | Meeting intelligence | (none identified) | not yet connected | — | — |
| 7 | Knowledge / files | Google Drive | not yet connected | — | — |

**Mechanism options:** `mcp` (MCP server), `script` (Python/Bash hitting an API, in `scripts/`), `export` (CSV/JSON dump pipeline), `key+ref` (`.env` key + `references/{tool}-api.md` guide), `not yet connected`.

When you wire a new tool, also save `references/{tool}-api.md` capturing endpoints, auth flow, and common queries — researched-once-saved-forever.
