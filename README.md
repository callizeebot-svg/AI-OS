# AI-OS — Betty's Operating Brain

> Agentic apps you own. Built on the [Agent-Native](https://github.com/BuilderIO/agent-native) framework.

AI-OS is Callistus's personal AI operating system — a suite of agentic apps that work together as Betty's brain. Every app has both a full UI and an AI agent that share the same database and state. Click it or ask for it — either way works.

## Apps

| App | Purpose | Template |
|-----|---------|----------|
| **Dispatch** | Betty's mission control — central hub, inbox, and agent orchestrator | `dispatch` |
| **Mail** | Email management with AI triage and smart replies | `mail` |
| **Calendar** | Scheduling, Google Calendar sync, booking page | `calendar` |
| **Content** | Notes, knowledge base, writing workspace | `content` |
| **Voice** | Voice interface — Cartesia TTS + Whisper STT | `voice` |
| **Forms** | Intake forms and structured data collection | `forms` |

## Quick Start

### Prerequisites
- Node.js 22+ (`nvm use` will pick the right version)
- pnpm 10+
- An Anthropic API key → [console.anthropic.com](https://console.anthropic.com)

### Setup

```bash
git clone https://github.com/callizeebot-svg/AI-OS.git
cd AI-OS
cp .env.example .env
# Fill in your API keys in .env — ANTHROPIC_API_KEY is the minimum
pnpm install
pnpm dev
```

### Add a new app

```bash
pnpm exec agent-native create <app-name> --template=<template>
```

Available templates: `dispatch`, `mail`, `calendar`, `content`, `voice`, `forms`, `analytics`, `slides`, `clips`, `design`, `videos`, `meeting-notes`, `images`, `calls`

### Develop a single app

```bash
pnpm --filter dispatch dev
pnpm --filter mail dev
```

### Deploy all apps behind one origin

```bash
agent-native deploy
# https://your-domain.com/mail/*       → mail
# https://your-domain.com/calendar/*   → calendar
# https://your-domain.com/dispatch/*   → dispatch
```

Same-origin deploy = shared login session + zero-config A2A between apps.

## Architecture

Every app is agent-native:

- **UI + Agent are equal citizens** — same database, same state, always in sync
- **Context-aware** — the agent knows what you're looking at; select text, hit Cmd+I, tell Betty what to do
- **SQL-backed memory** — per-user workspace with durable, customizable storage
- **A2A protocol** — apps discover and delegate to each other automatically
- **Self-improving** — Betty can add features, fix bugs, and refine the UI over time

## Project Structure

```
AI-OS/
├── .env                           # Shared secrets (ANTHROPIC_API_KEY, etc.)
├── packages/
│   ├── core/                      # Agent-Native core framework
│   ├── dispatch/                  # Dispatch shared library
│   ├── shared/                    # Betty-specific shared code + context
│   └── ...
├── templates/                     # Source templates for all apps
│   ├── dispatch/                  # Mission control template
│   ├── mail/                      # Email template
│   ├── calendar/                  # Calendar template
│   ├── content/                   # Notes/docs template
│   ├── voice/                     # Voice template
│   ├── forms/                     # Forms template
│   └── ...
└── apps/                          # Your workspace apps (created by `agent-native create`)
    ├── dispatch/
    ├── mail/
    └── ...
```

## The Best of Both Worlds

|                   | SaaS Tools         | Raw AI Agents       | AI-OS (Agent-Native)    |
| ----------------- | ------------------ | ------------------- | ----------------------- |
| **UI**            | Polished but rigid | None                | Full UI, fork & own it  |
| **AI**            | Bolted on          | Powerful            | Agent-first, integrated |
| **Customization** | Can't              | Instructions/skills | Agent modifies the app  |
| **Ownership**     | Rented             | Somewhat yours      | You own the code        |

## Community & Docs

- [Agent-Native Discord](https://discord.gg/qm82StQ2NC)
- [agent-native.com docs](https://agent-native.com)

## License

MIT
