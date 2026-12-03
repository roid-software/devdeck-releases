# Changelog

Changes in each DevDeck release, newest first.

## 0.2.4 - 2026-12-03

- Agents board: agents out of sight, their questions and answers
- Images travel with messages to agents on other machines
- Auto: code-model scores on the prose scale; lean judge runs
- hierarchy tests: follow the same-project team rule
- Auto: read agent output with blink-code-16M
- Agent Input: keep its rule across restarts
- Auto: a quick model settles close calls
- Composer → Claude Code / Codex: attached images arrive as images
- Images to agents: keep temp screenshots, ⌘V/drop images in terminals; tidy Send-to threads; composer font
- Network: show why an invited machine is not linked yet; log failed internet links
- net: spawn on the node's runtime, not tokio::spawn, from UI calls
- make dev/check: prune rustc's incremental cache, stop before a full disk

## 0.2.3 - 2026-12-02

- net: spawn on the node's runtime, not tokio::spawn, from UI calls
- make dev/check: prune rustc's incremental cache, stop before a full disk

## 0.2.2 - 2026-12-02

- Network over the internet: invite codes find machines anywhere
- macOS bundle: declare local network use and the sync Bonjour service

## 0.2.1 - 2026-12-02

- Update all machines: every DevDeck updates to the latest release and relaunches
- Agent Input: a collapsed box can be dragged to the bottom of the pane
- Project knowledge search defaults to blink-code-16M (no ONNX Runtime)
- Static models: int8 builds; add blink-code-16M
- Auto routing judges meaning with an on-device Model2Vec model
- Agent Input Auto: DevDeck picks who gets each message
- Release workflow raises the version itself; make publish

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
