# Changelog

Changes in each DevDeck release, newest first.

## 0.3.9 - 2026-12-22

- Webhook catcher test: waits for the request to be stored
- Updates: the installer is downloaded from the download bucket first
- Releases: every published version is copied to a download bucket

## 0.3.8 - 2026-12-21

- Checks: two app tests pass on a CI runner, and a hand run can name its range
- Terminals: a launch line too long for the tty is run from the environment

## 0.3.7 - 2026-12-21

- Sign-in test: the token-on-disk check walks the data folder's folders
- Sign-in: a redirect to a deployment that reports the same id is followed
- Checks: no rustfmt step (the code is not rustfmt-formatted)
- Reports: send queued crashes once the user says yes; order test uses a moving clock
- Reports: a batch refused as stale (clock off) stays queued
- Reports to Aikaara: crashes, error banners and feedback; Beta channel
- Agent launch on Windows: the line is typed in the shell's own language
- Hardware: DevDeck answers as the modem on an emulated UART
- Hardware: kicad_route, a maze router within physical limits
- Hardware: kicad_wiring, how the boards and chips of a product connect
- Hardware: manufacturing check of a board (fab limits, voltage, current, acid traps)
- Hardware: the user can open the whole product to the emulation agent

## 0.3.6 - 2026-12-10

- Hardware: Commands dropdown with the standard commands of what is running
- Hardware installer: Renode on Intel Macs from Renode's Homebrew tap
- Hardware: install the missing tools from the panel, on every platform
- Hardware: Renode windows switch; firmware consoles close without a reset
- Hardware: firmware consoles with the firmware's own commands; Clear; minimize to the top bar
- Hardware: an agent builds a design's emulation, with the user's permission
- Hardware: designs kept from agents on every machine; Add emulator writes the entry
- Hardware: Run and Flash through a non-AI pipeline; designs kept from agents
- Hardware: from the KiCad design to running firmware, watched by agents

## 0.3.5 - 2026-12-10

- Three unused imports the development build warned about
- Update check: asks the release page first, GitHub's API only when the page names no file
- Start at login: the background service brings its agents back before DevDeck is opened
- Phone messages run with DevDeck closed: a relay beside the hub in the background service
- Stale approvals: never open the task store of a project that has no tasks
- Tests: the hub mirror joined to the hub it follows, over JSON
- What runs out of sight is counted and listed; a Pikaara process opens its own store in a terminal
- Agent processes keep working with DevDeck closed: the hub runs in the background service
- Terminals on another machine: the background service runs on an SSH host

## 0.3.4 - 2026-12-10

- Window buttons: reachable on small screens and where the system draws no title bar
- Windows terminals: ConPTY by its own calling convention, a deeper stack, no abort on a failed start
- Fix the build: Autopilot's background task needs gpui's AppContext
- Pikaara as a process speaks JSON: a turn runs once, also across a restart
- Terminals after a restart: saved queue, Autopilot on, background terminals kept
- Release builds in minutes: no whole-program LTO by default, largest runners
- File and folder pickers: DevDeck's own when the system's cannot open
- Clone Git Repo: signs in when the repository asks
- Update check: reads the release page when GitHub's API refuses
- A restored terminal's old screen goes to the scrollback, not the screen
- A restored terminal shows what it showed before DevDeck stopped
- Background terminals: what keeps running is named, can be stopped, and is swept
- Hardware: KiCad designs, checked and exported with KiCad's own tool
- Terminals can run in a background service and outlive DevDeck
- Hardware: a product in several parts, each flashed its own way, any vendor

## 0.3.3 - 2026-12-10

- Agent terminals are told to carry on after a restart
- VS Code Copilot: its chats in Resume and Processes, DevDeck's tools in VS Code
- Hardware: real devices and emulators, for people and agents
- Agents run as processes carry on by themselves after a restart
- Command Center: factory runs, factory lines and prompt quality
- Release: installers wait in a draft staging release, not in workflow artifacts
- Release workflow keeps artifacts 3 days (store bundle 7): the org's artifact storage filled up
- Onboarding and a tour of the window
- Phone tasks run in the CLI's auto mode: no approval needed for routine work
- Phone: "allow all" allows the rest of the task; the question says how to answer
- Phone messages run without the laptop: approvals asked on the phone, yes/no answers them
- Processes in the app: agents run as JSON processes, DevDeck carries input and output between them
- Agent processes: coding agents as JSON child processes, DevDeck carrying input and output between them

## 0.3.2 - 2026-12-08

- Phone messages through Mark: the outcome goes back to WhatsApp, not "see DevDeck"
- Phone messages through Mark: any installed agent, picked by name or routed
- sumary.md skipped
- Settings: nine sections with Account first; Settings and sign-in on the top bar

## 0.3.1 - 2026-12-08

- Fix the Insomnia v5 test export: a color value closed its raw string early
- feat: add support for human-readable task summary

## 0.3.0 - 2026-12-08

- Ask Mark from the Agent Input: Mark on the To list, the developer's own key in the key store

## 0.2.9 - 2026-12-08

- Command Center: send prompts, agent time, PRs and tasks; a missing policy no longer blocks agents
- Round of small gaps: trust prompt, secrets, bell, keys, palette, history filters, multi-select, hookups
- BUILD_STATUS: current status and gap list
- Memory dialog: graph view and Export to Obsidian
- Agent link requests: queue, auto-approve, pending list, auto-arrange
- Repo panel: open a pull request from the current branch, toggle draft
- agent_cli tests keep anyhow as a dev-dependency
- Store package: the reserved app name is a setting (MSIX_DISPLAY_NAME)
- Release: the Store package check now stops a release
- Pikaara in DevDeck: permission modes, first prompt, model list, one conversation per session
- Drop four unused dependencies and three out-of-date TODO comments
- Windows: keep the staged files for the Store package in CI
- Windows: Microsoft Store package (MSIX), signed by the Store for free
- Command Center: a dashboard address leads DevDeck to its API
- Releases: GPG-sign SHA256SUMS.txt with the DevDeck release key

## 0.2.8 - 2026-12-07

- Release: the Store package check now stops a release
- Pikaara in DevDeck: permission modes, first prompt, model list, one conversation per session
- Drop four unused dependencies and three out-of-date TODO comments
- Windows: keep the staged files for the Store package in CI
- Windows: Microsoft Store package (MSIX), signed by the Store for free
- Command Center: a dashboard address leads DevDeck to its API
- Releases: GPG-sign SHA256SUMS.txt with the DevDeck release key

## 0.2.7 - 2026-12-07

- NATS tap: no panic on lines with leading multi-byte whitespace
- Workspace clippy lints for bug and leak hunting, plus `make clippy`
- Quit asks first when an editor tab has unsaved edits
- Agent messaging: real team leads, one peer list, every agent reachable, notes searchable
- Agent launch clears the shell's line before typing the command
- Working agents get their session recorded too

## 0.2.5 - 2026-12-03

- Pikaara is the default coding agent; devdeck-agent runs without prompts
- Agents collaborate without talking in circles
- Agent Input: questions scroll inside a small box; permissions stay with the user
- Agent questions: stop agents bouncing a question between them
- Agent Input: every agent's question, plain-words questions, review steps
- Dev builds stop asking for the Keychain password on every launch
- Agents resume their conversation after a restart
- Agent questions: faster, readable, answerable to the end, or by another agent
- Static analysis: four string slices that could panic on non-ASCII text
- Fix all build warnings
- Static analysis fixes: relay image names, phrase search
- Agent questions come to the Agent Input
- Composer: no panic on a non-ASCII character before an image token
- Agent Input: no pane pills while the shared box is shown
- make dev: RUST_BACKTRACE=1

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
