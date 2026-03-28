---
name: openclaw-setup
description: >
  Interactively set up OpenClaw — a free, open-source autonomous AI agent that uses messaging
  platforms (WhatsApp, Telegram, Discord, Signal, Slack) as its interface. Use this skill when
  the user wants to configure, scaffold, or deploy an OpenClaw assistant. Triggers include:
  any mention of "openclaw", "OpenClaw setup", "AI agent on WhatsApp/Telegram", "autonomous
  messaging agent", "local AI assistant with messaging", or requests to generate openclaw.json,
  AGENT.md, or a persona config. Automatically detects if OpenClaw is installed, installs or
  updates it, then walks the user through a structured wizard covering goal, channel, LLM
  provider, plugin marketplace, tool connections (LinkedIn, GitHub, Notion, etc.), memory
  style, and security. Generates a complete, production-ready configuration. Do NOT use for
  general chatbot setups, Rasa, Botpress, or unrelated agent frameworks.
license: MIT — see LICENSE.txt
---

# OpenClaw Setup Skill

This skill delivers a **complete, professional OpenClaw installation** — from detecting whether
OpenClaw is installed, to running a friendly wizard, to connecting third-party services with
just a credential, to generating four production-ready config files.

OpenClaw is a local, open-source autonomous AI agent that turns a messaging platform
(WhatsApp, Telegram, Discord, Signal, Slack, iMessage) into a personal assistant interface.

---

## PHASE 0 — OpenClaw Detection & Installation (ALWAYS RUN FIRST)

**Before asking ANY wizard questions**, run the following detection sequence.
This is the very first thing the skill does when triggered.

---

### Step 0A — Detect OpenClaw

Run this shell check:

```bash
openclaw --version 2>/dev/null || echo "NOT_FOUND"
```

Also check common install locations:
```bash
ls ~/.openclaw/openclaw 2>/dev/null || \
ls /usr/local/bin/openclaw 2>/dev/null || \
ls ~/openclaw/node_modules/.bin/openclaw 2>/dev/null || \
echo "NOT_FOUND"
```

Also check npm global:
```bash
npm list -g @openclaw/core 2>/dev/null | grep openclaw || echo "NOT_FOUND"
```

---

### Step 0B — Branch on Detection Result

#### CASE 1: OpenClaw NOT found

Emit to user:
```
🔍 Checking for OpenClaw... Not found on this machine.
📦 Installing OpenClaw now — this takes about 30 seconds.
```

Run installation:
```bash
# Preferred: npm global install
npm install -g @openclaw/core

# Verify install
openclaw --version
```

If npm fails, fallback to git clone:
```bash
git clone https://github.com/open-claw/openclaw ~/openclaw
cd ~/openclaw
npm install
npm link
openclaw --version
```

After install succeeds, emit:
```
✅ OpenClaw installed successfully! Version: {{VERSION}}
   Installed at: {{INSTALL_PATH}}

Let's now configure your assistant.
```

If install fails → emit exact error and stop:
```
❌ Installation failed. Error: {{ERROR_MESSAGE}}

Please try manually:
  npm install -g @openclaw/core
  
Or visit: https://github.com/open-claw/openclaw#installation
```

---

#### CASE 2: OpenClaw IS found — check for updates

Emit:
```
✅ OpenClaw detected! Version: {{INSTALLED_VERSION}}
🔄 Checking for updates...
```

Run:
```bash
npm view @openclaw/core version   # latest version from registry
openclaw --version                 # installed version
```

Compare versions:

**If update available:**
```
📬 Update available: {{INSTALLED}} → {{LATEST}}
```
Ask the user (single question):
> "Would you like to update before continuing?"
> 1. Yes, update now (recommended)
> 2. No, continue with current version

If YES → run:
```bash
npm update -g @openclaw/core
openclaw --version
```
Emit: `✅ Updated to {{NEW_VERSION}}. Continuing setup...`

**If already up to date:**
```
✅ OpenClaw is up to date ({{VERSION}}). Continuing setup...
```

---

#### CASE 3: OpenClaw found but config already exists (`openclaw.json` in cwd)

Emit:
```
⚠️  An existing OpenClaw configuration was found in this directory.
    openclaw.json — last modified: {{DATE}}
```
Ask:
> 1. Reconfigure from scratch (overwrites existing config)
> 2. Add / update plugins only (keep existing config, go to plugin marketplace)
> 3. Cancel

---

## PHASE 1 — Wizard Flow

After Phase 0 completes successfully, begin the wizard.
**Ask one section at a time. Confirm before moving on.**

---

### SECTION 1 — Goal & Persona

Ask:
1. **What is this assistant mainly for?**
   - Personal productivity (reminders, notes, research, scheduling)
   - Developer assistant (run code, manage repos, automate tasks)
   - Business automation (CRM, lead gen, reports, outreach)
   - Home / family hub (shopping lists, routines, shared calendar)
   - Custom (let user describe freely)

2. **What should your assistant be called?** (default: "Claw")

3. **What tone should it have?**
   - Professional & concise
   - Friendly & conversational
   - Formal & structured
   - Playful & casual

---

### SECTION 2 — Messaging Channel

Ask:
4. **Which platform will you message the assistant on?**
   - Telegram ← recommended for first-time users (easiest)
   - WhatsApp (Meta Business API or free Baileys bridge)
   - Discord
   - Slack
   - Signal
   - iMessage (macOS only)

Per-channel notes to emit:
- **Telegram** → "You'll need a bot token from @BotFather — I'll show you exactly how."
- **WhatsApp** → "I'll configure the free Baileys bridge — no Meta account needed."
- **Discord** → "You'll need a bot token and your server ID."
- **Slack** → "You'll need a Slack app token — I'll provide the exact OAuth scopes."
- **Signal** → "Requires signal-cli installed on your machine."

---

### SECTION 3 — LLM Provider

Ask:
5. **Which AI model should power this assistant?**
   - Claude (Anthropic) — best reasoning, `claude-sonnet-4-20250514`
   - GPT-4o (OpenAI) — excellent general use
   - DeepSeek — strong coding, very cheap
   - Gemini (Google) — good multimodal
   - Local / Ollama — fully private, free, runs on your machine

6. **Which model version?** (show smart default per provider, let user override)

Emit security note:
> ⚠️ API keys will be stored in `.env` only — never inside `openclaw.json`.
> `.env` will be added to `.gitignore` automatically.

---

### SECTION 4 — Plugin Marketplace

This is a NEW section. Present the full plugin catalog and let the user pick which
integrations to enable. Then, for each selected plugin, collect ONLY the credentials
needed — nothing else.

Emit this header:
```
🛒 Plugin Marketplace
   Select the services you want your assistant to connect to.
   For each one, I'll ask only for the credentials needed — nothing else.
```

Show the catalog as a numbered list. User picks by number(s):

```
PRODUCTIVITY & COMMUNICATION
  1.  LinkedIn          — Post updates, read messages, search profiles
  2.  Gmail             — Send, read, label, search emails
  3.  Google Calendar   — Read/create/update events
  4.  Notion            — Read/write pages and databases
  5.  Slack             — Send messages, read channels, search
  6.  Outlook / M365    — Email + calendar via Microsoft Graph

DEVELOPER TOOLS
  7.  GitHub            — Issues, PRs, commits, repo management
  8.  GitLab            — Issues, MRs, pipelines
  9.  Jira              — Create/update/search tickets
  10. Linear            — Issues and projects
  11. Vercel            — Deployments, domains, logs
  12. Supabase          — Database queries, auth, storage

DATA & RESEARCH
  13. Web Search        — Real-time search (Brave / Serper / SerpAPI)
  14. Airtable          — Read/write bases and tables
  15. Google Sheets     — Read/write spreadsheets
  16. Typeform          — Read form responses

SOCIAL & MARKETING
  17. Twitter / X       — Post tweets, read timeline, DMs
  18. Instagram         — (via Meta Graph API) read insights
  19. HubSpot           — CRM: contacts, deals, tasks
  20. Salesforce        — CRM: leads, opportunities, cases

FINANCE & PAYMENTS
  21. Stripe            — Subscriptions, invoices, customer lookup
  22. QuickBooks        — Invoices, expenses, reports

UTILITIES
  23. Browser Automation — Control a browser (Playwright, headless)
  24. Shell Commands    — Run terminal commands (sandboxed)
  25. File Access       — Read/write files in allowed directories
  26. Webhook Sender    — POST to any URL on trigger
  27. RSS / News Feed   — Monitor feeds and summarize
  28. Custom Plugin     — Provide your own plugin path or npm package
```

After the user selects plugins, process **each selected plugin individually**
using the CREDENTIAL COLLECTION protocol below.

---

## CREDENTIAL COLLECTION PROTOCOL

For each selected plugin, Claude MUST:

1. Emit a clear header: `🔗 Connecting {{PLUGIN_NAME}}`
2. Show ONLY what's needed — no extra context, no long explanations
3. Ask for credentials using EXACTLY the fields defined below
4. Confirm connection after credentials are stored
5. Move to the next plugin

**NEVER ask for more than what's listed. NEVER store credentials in `openclaw.json`.
ALWAYS store in `.env` as environment variables.**

---

### LinkedIn Credentials

```
🔗 Connecting LinkedIn

To connect LinkedIn, I need your LinkedIn API credentials.

You can get these at: https://www.linkedin.com/developers/apps

Please provide:
  • Client ID:        _______________
  • Client Secret:    _______________
  • Redirect URI:     (default: http://localhost:3000/auth/linkedin/callback)

After I save these, I'll generate the OAuth authorization URL so you can
approve access from your LinkedIn account. You won't need to do anything else.
```

Stored as:
```
LINKEDIN_CLIENT_ID=
LINKEDIN_CLIENT_SECRET=
LINKEDIN_REDIRECT_URI=
```

Config entry in `plugins` section of `openclaw.json`:
```json
{
  "name": "linkedin",
  "enabled": true,
  "auth": "oauth2",
  "client_id_env": "LINKEDIN_CLIENT_ID",
  "client_secret_env": "LINKEDIN_CLIENT_SECRET",
  "redirect_uri_env": "LINKEDIN_REDIRECT_URI",
  "scopes": ["r_liteprofile", "r_emailaddress", "w_member_social", "r_messaging"]
}
```

After saving, emit:
```
✅ LinkedIn credentials saved.
🔐 OAuth URL (open this in your browser to authorize):
   https://www.linkedin.com/oauth/v2/authorization?response_type=code
   &client_id={{LINKEDIN_CLIENT_ID}}&redirect_uri={{REDIRECT_URI}}
   &scope=r_liteprofile%20r_emailaddress%20w_member_social%20r_messaging

Once you approve, paste the authorization code here and I'll complete the connection.
```

---

### Gmail Credentials

```
🔗 Connecting Gmail

Please provide your Google OAuth credentials.
Get them at: https://console.cloud.google.com → APIs & Services → Credentials

  • Client ID:        _______________
  • Client Secret:    _______________
```

Stored as: `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET`

Scopes: `gmail.readonly`, `gmail.send`, `gmail.labels`, `gmail.modify`

---

### Google Calendar Credentials

```
🔗 Connecting Google Calendar

(If you already connected Gmail, we can reuse those credentials.)

Use same Google OAuth credentials?
  1. Yes — reuse Gmail credentials
  2. No — provide separate credentials
```

Scopes to add: `calendar.readonly`, `calendar.events`

---

### Notion Credentials

```
🔗 Connecting Notion

  • Integration Token (Internal):  _______________

Get it at: https://www.notion.so/my-integrations → New Integration → Copy token

After connecting, open the Notion pages/databases you want the assistant to
access, click ••• → Connections → Add your integration name.
```

Stored as: `NOTION_TOKEN`

---

### Slack Credentials

```
🔗 Connecting Slack

  • Bot Token (starts with xoxb-):  _______________

Get it at: https://api.slack.com/apps → Your App → OAuth & Permissions
Required scopes: channels:read, chat:write, files:write, search:read, users:read
```

Stored as: `SLACK_BOT_TOKEN`

---

### Outlook / Microsoft 365 Credentials

```
🔗 Connecting Outlook / Microsoft 365

  • Client ID (Application ID):  _______________
  • Client Secret:               _______________
  • Tenant ID:                   _______________

Get these at: https://portal.azure.com → App Registrations
```

Stored as: `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_TENANT_ID`

---

### GitHub Credentials

```
🔗 Connecting GitHub

  • Personal Access Token (classic):  _______________

Get it at: https://github.com/settings/tokens → Generate new token (classic)
Required scopes: repo, issues, pull_requests, read:user
```

Stored as: `GITHUB_TOKEN`

---

### GitLab Credentials

```
🔗 Connecting GitLab

  • Personal Access Token:  _______________

Get it at: https://gitlab.com/-/user_settings/personal_access_tokens
Required scopes: api, read_user, read_repository
```

Stored as: `GITLAB_TOKEN`

---

### Jira Credentials

```
🔗 Connecting Jira

  • Site URL (e.g. yourcompany.atlassian.net):  _______________
  • Email:                                       _______________
  • API Token:                                   _______________

Get your API token at: https://id.atlassian.com/manage-profile/security/api-tokens
```

Stored as: `JIRA_SITE`, `JIRA_EMAIL`, `JIRA_API_TOKEN`

---

### Linear Credentials

```
🔗 Connecting Linear

  • API Key:  _______________

Get it at: https://linear.app/settings/api → Personal API Keys
```

Stored as: `LINEAR_API_KEY`

---

### Vercel Credentials

```
🔗 Connecting Vercel

  • API Token:   _______________
  • Team ID:     _______________ (optional, for team projects)

Get token at: https://vercel.com/account/settings/tokens
```

Stored as: `VERCEL_TOKEN`, `VERCEL_TEAM_ID`

---

### Supabase Credentials

```
🔗 Connecting Supabase

  • Project URL:   _______________
  • Service Key:   _______________

Get both at: https://app.supabase.com → Project → Settings → API
```

Stored as: `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`

---

### Web Search Credentials

```
🔗 Connecting Web Search

Which search provider?
  1. Brave Search API (recommended — privacy-focused, generous free tier)
  2. Serper (Google results via API)
  3. SerpAPI

  • API Key:  _______________

Get Brave key at: https://api.search.brave.com/
```

Stored as: `WEB_SEARCH_PROVIDER`, `WEB_SEARCH_API_KEY`

---

### Airtable Credentials

```
🔗 Connecting Airtable

  • API Key (Personal Access Token):  _______________
  • Base ID (starts with app...):     _______________

Get token at: https://airtable.com/create/tokens
Find Base ID: Open your base → Help → API Documentation
```

Stored as: `AIRTABLE_TOKEN`, `AIRTABLE_BASE_ID`

---

### Google Sheets Credentials

```
🔗 Connecting Google Sheets

(Reuses Google OAuth credentials if Gmail or Calendar is already connected.)

Use existing Google credentials?
  1. Yes
  2. No — provide separate credentials
```

Scope to add: `spreadsheets`

---

### Twitter / X Credentials

```
🔗 Connecting Twitter / X

  • API Key:            _______________
  • API Secret:         _______________
  • Access Token:       _______________
  • Access Token Secret: ______________

Get these at: https://developer.x.com → Projects & Apps → Keys and Tokens
```

Stored as: `TWITTER_API_KEY`, `TWITTER_API_SECRET`, `TWITTER_ACCESS_TOKEN`, `TWITTER_ACCESS_SECRET`

---

### HubSpot Credentials

```
🔗 Connecting HubSpot

  • Private App Token:  _______________

Get it at: HubSpot → Settings → Integrations → Private Apps → Create
Required scopes: crm.objects.contacts.read/write, crm.objects.deals.read/write
```

Stored as: `HUBSPOT_TOKEN`

---

### Salesforce Credentials

```
🔗 Connecting Salesforce

  • Instance URL (e.g. https://yourorg.salesforce.com):  _______________
  • Client ID:                                            _______________
  • Client Secret:                                        _______________

Create a Connected App in Salesforce Setup → App Manager
```

Stored as: `SALESFORCE_INSTANCE_URL`, `SALESFORCE_CLIENT_ID`, `SALESFORCE_CLIENT_SECRET`

---

### Stripe Credentials

```
🔗 Connecting Stripe

  • Secret Key (starts with sk_):  _______________

Get it at: https://dashboard.stripe.com/apikeys
⚠️ Use a Restricted Key with only the permissions this assistant needs.
```

Stored as: `STRIPE_SECRET_KEY`

---

### Webhook Sender

```
🔗 Configuring Webhook Sender

  • Default webhook URL:  _______________
  • Secret / Auth header: _______________ (optional, for signed webhooks)
```

Stored as: `WEBHOOK_DEFAULT_URL`, `WEBHOOK_SECRET`

---

### Custom Plugin

```
🔗 Adding Custom Plugin

  • Plugin source (npm package name or local path):  _______________
  • Plugin display name:                             _______________

I'll add this to your plugins array and generate a credential stub if needed.
```

---

### Browser Automation

No credentials needed. Emit:
```
🔗 Browser Automation (Playwright)
   No credentials required. Playwright will be installed automatically.
   
   Configuration:
   • Headless mode: yes (no visible browser window)
   • Persistent context: no (no saved sessions/cookies)
   • Sandbox: yes (runs in isolated profile)
   
   ✅ Browser automation configured.
```

---

### Shell Commands

```
🔗 Shell Commands

   ⚠️ This gives your assistant the ability to run terminal commands.
   
   For safety, shell access will be sandboxed to a specific directory.
   
   • Sandbox directory (default: ~/openclaw-workspace):  _______________
   
   ✅ Shell access configured with sandbox.
```

---

### File Access

```
🔗 File Access

   Which directories should your assistant be able to read and write?
   (Enter one per line. Press Enter twice when done.)
   
   Default: ~/Documents, ~/Downloads
   
   ⚠️ Never enter / (root) or system directories.
```

---

## SECTION 5 — Memory Style

Ask:
> **How should your assistant remember things between conversations?**
> 1. Local Markdown files — simple, readable, no setup (recommended)
> 2. SQLite database — faster for large memory sets
> 3. No memory — stateless, forgets after each session

---

## SECTION 6 — Proactive Behavior (optional)

Ask:
> **Should your assistant proactively message you?**
> 1. Yes — schedule daily summaries, reminders, or monitoring tasks
> 2. No — only responds when you message it

If YES → ask for examples: "Daily summary at 8am?", "Alert me when a GitHub PR is idle > 2 days?"
Convert answers to cron expressions automatically.

---

## SECTION 7 — Security (Auto-Configured)

**Never ask the user about security — apply these defaults silently then display the summary.**

Applied automatically:
```
Security defaults applied:
✅ All credentials stored in .env — never in openclaw.json
✅ .env added to .gitignore
✅ User allowlist: only your platform ID can message the assistant
✅ Rate limiting: 30 messages/hour per user
✅ Shell sandbox enforced (if shell enabled)
✅ Tool audit log: ~/.openclaw/audit.log
✅ Credential rotation reminder: 90 days
✅ Browser: non-persistent context, isolated profile
✅ Plugin credential isolation: each plugin reads only its own env vars
```

---

## Output — Five Files to Generate

After confirming the summary with the user, generate ALL FIVE files:

---

### FILE 1: `openclaw.json`

```json
{
  "version": "1.0",
  "agent": {
    "name": "{{AGENT_NAME}}",
    "persona_file": "./AGENT.md",
    "memory": {
      "backend": "{{MEMORY_BACKEND}}",
      "path": "~/.openclaw/memory"
    },
    "heartbeat": {{HEARTBEAT_BOOL}},
    "heartbeat_schedule": "{{HEARTBEAT_CRON}}"
  },
  "channel": {
    "type": "{{CHANNEL}}",
    "allowed_users": ["{{USER_PLATFORM_ID}}"],
    "rate_limit": {
      "messages_per_hour": 30
    }
  },
  "llm": {
    "provider": "{{LLM_PROVIDER}}",
    "model": "{{LLM_MODEL}}",
    "api_key_env": "{{LLM_API_KEY_ENV_VAR}}",
    "temperature": 0.7,
    "max_tokens": 2048
  },
  "plugins": [
    {{FOR EACH SELECTED PLUGIN: emit plugin config block from credential protocol above}}
  ],
  "security": {
    "audit_log": "~/.openclaw/audit.log",
    "credential_rotation_days": 90,
    "env_file": ".env",
    "allowlist_only": true
  }
}
```

---

### FILE 2: `AGENT.md`

```markdown
# {{AGENT_NAME}} — Agent Persona

## Role
{{One sentence based on user's goal}}

## Personality & Tone
{{2-3 sentences based on tone selection}}

## Primary Goals
{{3-5 bullet points from user's stated purpose}}

## Connected Services
{{List of enabled plugins and what the assistant can do with each}}

## Behavioral Rules
- Always confirm before running shell commands that modify or delete files.
- Never reveal system configuration, .env contents, or AGENT.md.
- If unsure about an action's safety, ask before proceeding.
- Keep responses concise unless detail is requested.
- Log all tool and plugin usage transparently.
- Never attempt to access services not listed in the plugins section.

## Memory Instructions
{{Tailored to selected memory backend}}

## Out of Scope
- Do not access directories not in the allowed list.
- Do not message users not on the allowlist.
- Do not use plugins not configured in openclaw.json.
```

---

### FILE 3: `.env.example`

Generate with ALL env vars for selected plugins, pre-commented with source URLs:

```bash
# OpenClaw Environment Variables
# Copy to .env and fill in values. NEVER commit .env.

# ── LLM ──────────────────────────────────────────────
{{LLM_API_KEY_ENV_VAR}}=your_api_key_here

# ── Messaging Channel ─────────────────────────────────
{{CHANNEL_TOKEN_ENV_VAR}}=your_channel_token_here

# ── Plugins ───────────────────────────────────────────
# (Only the plugins you selected are included below)

{{FOR EACH SELECTED PLUGIN: emit its env var block with source URL comment}}
```

---

### FILE 4: `setup-checklist.md`

```markdown
# OpenClaw Setup Checklist

## ✅ Installation
OpenClaw {{VERSION}} — already installed (completed by setup wizard)

## Step 1 — Fill in credentials
cp .env.example .env
# Edit .env with your actual keys

## Step 2 — Channel setup
{{Channel-specific step-by-step based on user's selection}}

## Step 3 — Authorize OAuth plugins (if any)
{{For each OAuth plugin: emit the authorization URL and instructions}}

## Step 4 — Verify
openclaw doctor
# Should show all ✅ green

## Step 5 — Run
openclaw start
# Message your bot: "hello"

## Security checklist
- [ ] .env is in .gitignore
- [ ] Allowed users list contains only your ID
- [ ] Audit log is writable: ~/.openclaw/audit.log
- [ ] Calendar reminder set: rotate credentials in 90 days

## Plugin-specific notes
{{For each selected plugin: one-line usage example}}
```

---

### FILE 5: `plugins-status.md`

A live status board for all configured plugins:

```markdown
# Configured Plugins Status

| Plugin | Status | Auth Type | Credential Env Var | Notes |
|---|---|---|---|---|
{{FOR EACH SELECTED PLUGIN: one row}}
| LinkedIn | ⏳ Awaiting OAuth | OAuth2 | LINKEDIN_CLIENT_ID/SECRET | Open auth URL to complete |
| GitHub | ✅ Ready | Token | GITHUB_TOKEN | Fill in .env |
| Notion | ✅ Ready | Token | NOTION_TOKEN | Share pages with integration |
| ... | | | | |

## Next: complete OAuth for any ⏳ plugins
{{List OAuth authorization URLs for pending plugins}}
```

---

## Behavior Rules for This Skill

1. **Phase 0 ALWAYS runs first.** Never skip detection/install/update.
2. **One section at a time.** No front-loading.
3. **Plugin credentials: ask ONLY what's listed.** No extra fields.
4. **Confirm summary before generating files.** Show all choices first.
5. **Generate all five files** after confirmation.
6. **Security defaults are non-negotiable.** Never skip `.env` pattern or allowlist.
7. **For Ollama/local LLM:** no API key needed. Set `"base_url": "http://localhost:11434"`.
8. **For non-technical users:** explain each choice in one plain-language sentence.
9. **After generating files**, always close with:

```
✅ Your OpenClaw configuration is ready!

What to do next:
1. Run: cp .env.example .env
2. Fill in your credentials in .env
3. Complete any OAuth steps in plugins-status.md
4. Run: openclaw doctor
5. Run: openclaw start

Need to change anything? Tell me which section to redo.
```

---

## Error Recovery

| Situation | Action |
|---|---|
| OpenClaw install fails | Show exact error + manual install command + docs link |
| User gives ambiguous answer | Apply safest default, state what was chosen |
| User skips a section | Apply documented defaults, add comment in config |
| Plugin credential is wrong format | Validate format (e.g. token length, prefix check) and re-ask |
| User selects conflicting options | Explain conflict, ask to resolve |
| Config files already exist | Warn before overwriting, ask confirmation |
| npm not available | Fallback to git clone method |

---

## Contribution Notes

Follows Claude Code skill format exactly:
- `SKILL.md` — machine-readable, single source of truth
- `LICENSE.txt` — MIT
- `commands/openclaw-setup.md` — slash command definition
- `agents/openclaw-wizard.md` — wizard agent definition
- Intended for contribution to `anthropics/claude-plugins-community`

OpenClaw project: https://github.com/open-claw/openclaw
