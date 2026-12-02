# Changelog

Changes in each DevDeck release, newest first.

## 0.2.0 - 2026-12-02

Agents that work together, and one Agent Input for the whole window.

- Agents can message each other: same-project agents find, send, ask and reply with
  `devdeck-agent`, address agents on other Macs as `name@machine`, and team sends brief
  every member. `ask` stops early when the other agent ends its turn without answering.
- The orchestrator skill is installed into every agent CLI at startup.
- Mesh networking between DevDeck instances: signed identities, trusted links, an agent
  bus and replay protection. A Network panel shows peers and their work.
- One floating Agent Input for the window, with a "Send in" picker for any pane, background
  terminal or other project. Agent CLIs run interactively in background terminals instead
  of one-shot `-p` / `exec` runs.
- Agent handoff, `/handoff`, `/conversation` and `/worktrees` commands, and session
  history for 21 agent CLIs.
- Orchestration: chart editor, runs, usage, defaults and diagnosis; work is routed to the
  model tier it needs.
- Resource Manager counts each terminal's processes under that terminal, not under DevDeck.
- RabbitMQ Inspector, Mobile dialog (adb / simctl mirror), Getting Started checklist,
  saved layouts and more layout presets, dock badge for agents waiting on you.
- Update check against the public releases repository.
- ONNX Runtime loads on demand instead of being linked in.

## 0.1.0 - 2026-11-30

First public build of DevDeck.

- Installers for macOS (Apple Silicon and Intel), Windows and Linux.
- The builds are not code-signed yet, so macOS and Windows warn before the first launch.
  The README explains how to open the app anyway.
