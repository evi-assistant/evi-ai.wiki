# eVi feature guides

Deep-dive docs for every feature area — overview, how it works, setup, usage
(CLI/REPL/Web), and worked examples. For the one-page catalog see
[eVi feature reference](features); for config keys see
[Configuration](configuration); for surface coverage see
[Surface parity — CLI ↔ Web ↔ Desktop](cli-parity); for who can reach the web server (access
tokens, the desktop app's LAN token, containers) see
[Security: who can reach eVi's web server](security).

## Guides

- [First run](features-onboarding) — what the first-run screen offers, the verified backend switch and its rollback
- [Managed local runtime](features-runtime) — eVi's own llama.cpp: setup, model catalog, GPU, your own build (`evi runtime`, `evi model`)
- [Chat channels (Telegram)](features-channels) — message eVi from your phone; pairing, the channel toolset (`evi channel`)
- [The Companion](features-companion) — the opt-in, read-only proactive watcher: check-ins, the morning brief, the feed, proposals you approve (`evi companion`, Settings → Companion)
- [Steering a running turn](features-steering) — type while eVi works; applied at the next step
- [Agents & Orchestration](features-agents) — subagents, `delegate`, parallel research, workflows, dispatch, federation
- [Task queue](features-tasks) — tasks tracked in the repository, run in a worktree under the implementer policy, verified only by the director's signature (`evi task`, `evi attest`; over MCP with `evi mcp serve --categories agent`)
- [Evidence bundles and provenance](features-evidence) — what each task run did (diff, eVi's own checks with junit, a redacted transcript excerpt), commit messages with provenance trailers, `evi stats --provenance` (`evi evidence`)
- [Ultracode](features-ultracode) — exhaustive multi-agent pipeline for one hard task (`evi ultracode` / `/ultra`)
- [Content Guardrails](features-guardrails) — regex + LLM-judge + offline classifier rules
- [Plugins & Marketplace](features-plugins) — bundled commands/skills/hooks/MCP/agents + `plugin search/install`
- [Skills](features-skills) — markdown instruction packets the model loads on demand (`invoke_skill`)
- [Slash commands](features-slash-commands) — built-in `/cmd` controls + user/plugin command templates
- [Evals](features-evals) — `evi eval` suites that check the answer and what the run did (tools, files, commands) in a throwaway workspace under the implementer policy; pass rates over N runs, reports, `evi eval compare`, the fake backend, the `evals/self` qualification suite and its baseline gate (`evi eval baseline record`), `evi models recommend --verify`, judge rubrics, scheduled evals
- [Voice](features-voice) — TTS engines (system/coqui/f5/piper), STT, AutoSpeaker/Listener
- [Sessions, Resume, Handoff, Import, Checkpoints](features-sessions) — including `evi sessions import` from Claude Code and Codex
- [Hooks](features-hooks) — tool + lifecycle events, command or HTTP
- [Structured Outputs & Batch](features-structured-and-batch) — JSON-Schema output + `evi batch`
- [Permissions & Sandbox](features-permissions-and-sandbox) — modes, rules, trusted dirs/domains, OS sandbox
- [Secret redaction](features-secret-redaction) — API keys and tokens become `[REDACTED:<kind>]` in transcripts, logs and tool-call displays
- [MCP](features-mcp) — client (`mcp.json`) + server (`evi mcp serve`), and the opt-in `agent` category: the director's task API
- [Recipes, Routines, Scheduled tasks, Channels](features-automation) — session channels (alerts into a live web session)
- [Web & Desktop](features-web-desktop) — settings (groups, explainers, health banners), multi-user, deep links, updater
- [Observability](features-observability) — OpenTelemetry, `evi stats`, crash reports
- [Memory & Context](features-memory-context) — memory tags, `/context`, compaction


---

_Generated from [`docs/features/README.md`](https://github.com/evi-assistant/evi-ai/blob/main/docs/features/README.md) — edit there, not here._
