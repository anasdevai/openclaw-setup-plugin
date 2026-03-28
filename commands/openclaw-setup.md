# Command: /openclaw-setup

**Trigger**: `/openclaw-setup`

**Description**: Launch the OpenClaw setup wizard. Guides you through configuring a
complete, production-ready OpenClaw autonomous AI agent — covering your goal, messaging
channel, LLM provider, tools, memory, and security. Outputs four ready-to-use files:
`openclaw.json`, `AGENT.md`, `.env.example`, and `setup-checklist.md`.

---

## Usage

```
/openclaw-setup
```

No arguments required. The wizard will ask everything it needs.

**Optional flags:**

```
/openclaw-setup --channel telegram     # Skip channel question, pre-select Telegram
/openclaw-setup --llm claude           # Pre-select Claude as LLM provider
/openclaw-setup --quick                # Use all recommended defaults, ask only name + channel
/openclaw-setup --regenerate           # Re-run wizard and overwrite existing config files
```

---

## What It Does

1. Asks 7 sections of questions — one at a time, conversationally
2. Applies secure defaults automatically (no API keys in config, allowlist, sandbox, audit log)
3. Generates all four configuration files in your current directory
4. Provides a setup checklist with exact commands to install and run OpenClaw

---

## Output Files

| File | Purpose |
|---|---|
| `openclaw.json` | Main agent configuration |
| `AGENT.md` | Agent persona and behavioral rules |
| `.env.example` | Template for API keys (copy to `.env`) |
| `setup-checklist.md` | Step-by-step installation guide |

---

## Examples

**Start fresh:**
```
/openclaw-setup
```

**Quick setup for Telegram + Claude:**
```
/openclaw-setup --channel telegram --llm claude
```

**Reset and reconfigure:**
```
/openclaw-setup --regenerate
```

---

## Skill Reference

This command invokes: `skills/openclaw-setup/SKILL.md`
