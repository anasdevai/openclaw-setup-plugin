# Changelog

All notable changes to this project are documented in this file.

Format: [Semantic Versioning](https://semver.org/) — `MAJOR.MINOR.PATCH`

---

## [1.0.0] — 2026-03-29

### Added

#### Phase 0 — Auto-detect, Install & Update
- Detects whether OpenClaw is installed before asking any questions
- Installs via `npm install -g @openclaw/core` with git clone fallback
- Checks for updates and offers one-click upgrade if outdated
- Handles existing configs: reconfigure, plugins-only update, or cancel

#### Phase 1 — Guided Wizard (7 sections)
- **Section 1 — Goal & Persona**: assistant purpose, name, tone
- **Section 2 — Messaging Channel**: Telegram, WhatsApp (Baileys), Discord, Slack, Signal, iMessage
- **Section 3 — LLM Provider**: Claude, GPT-4o, DeepSeek, Gemini, Ollama (local)
- **Section 4 — Plugin Marketplace**: 28 integrations with credential-only collection per service
- **Section 5 — Memory**: Markdown files, SQLite, or stateless
- **Section 6 — Proactive Behavior**: scheduled summaries and reminders via cron
- **Section 7 — Security**: auto-applied defaults, shown as a summary (no user input needed)

#### Plugin Marketplace (28 integrations)
LinkedIn · Gmail · Google Calendar · Notion · Slack · Outlook/M365 · GitHub · GitLab ·
Jira · Linear · Vercel · Supabase · Web Search · Airtable · Google Sheets · Typeform ·
Twitter/X · Instagram · HubSpot · Salesforce · Stripe · QuickBooks · Browser Automation ·
Shell Commands · File Access · Webhook Sender · RSS/News Feed · Custom Plugin

#### Output Files
- `openclaw.json` — main agent configuration (credentials referenced via env var names only)
- `AGENT.md` — agent persona and behavioral rules
- `.env.example` — API key template (copy to `.env`)
- `setup-checklist.md` — step-by-step installation guide per channel
- `plugins-status.md` — live auth status board for all connected plugins

#### Security Defaults (auto-applied)
- All credentials in `.env` — never in `openclaw.json`
- `.env` added to `.gitignore`
- User allowlist (only your platform ID can message the agent)
- Rate limiting: 30 messages/hour per user
- Shell sandbox restricted to allowed directories
- Tool audit log at `~/.openclaw/audit.log`
- Credential rotation reminder at 90 days
- Browser runs in non-persistent, isolated context
- Plugin credential isolation (each plugin reads only its own env vars)

#### Slash Command & Agent
- `/openclaw-setup` command with `--channel`, `--llm`, `--quick`, `--regenerate` flags
- `openclaw-wizard` agent with smart defaults, one-section-at-a-time flow, and conflict resolution

---

[1.0.0]: https://github.com/anasdevai/openclaw-setup-plugin/releases/tag/v1.0.0
