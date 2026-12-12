# Perilla v0.2.0

A major feature expansion beyond v0.1.0 (workspace retrieval + tasks). Perilla is now a local small-model workbench that sits alongside your frontier coding agents across harnesses.

## What's New

- **Agent Controls (`command-guard` & `test-run-gate`)** — Local pre-tool guardrails that catch destructive shell/file commands (deterministic rules + CPU-friendly classifier) and prevent agents from spamming redundant full-suite test runs.
- **Research Journal (MCP)** — Track hypotheses, attach experiment runs, and maintain one authoritative `currentResults` verdict in local SQLite (`create-hypothesis`, `register-experiment`, `update-hypothesis`, `get-hypothesis`).
- **Companion Studio & Local Reactions** — Built-in studio to create or edit installed companions, swap individual state artwork from local files, generate missing states via OpenRouter, and run terse local reactions tuned for small models like Gemma 4 E2B.
- **Expanded Harness Support** — One-click MCP and hook wiring for Claude Code, Codex CLI, Mistral Vibe, Pi, and Cursor.
- **Console UI & Onboarding** — Redesigned sharp console UI (including the Redline, Perilla Light, and Dusk themes), unified 3-tab activity window (Response Log, Chat, Projects), and a guided first-run onboarding walkthrough.

## Downloads

- **macOS (Apple Silicon):** `perilla_0.2.0_aarch64.dmg`
- **Linux (x86_64):** `perilla_0.2.0_amd64.deb`

Full setup instructions and retrieval benchmarks are available at [perillalabs.ai](https://perillalabs.ai).
