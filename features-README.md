# eVi feature guides

Deep-dive docs for every feature area — overview, how it works, setup, usage
(CLI/REPL/Web), and worked examples. For the one-page catalog see
[eVi feature reference](features); for config keys see
[Configuration](configuration); for surface coverage see
[Surface parity — CLI ↔ Web ↔ Desktop](cli-parity).

## Guides

- [Agents & Orchestration](features-agents) — subagents, `delegate`, parallel research, workflows, dispatch, federation
- [Ultracode](features-ultracode) — exhaustive multi-agent pipeline for one hard task (`evi ultracode` / `/ultra`)
- [Content Guardrails](features-guardrails) — regex + LLM-judge + offline classifier rules
- [Plugins & Marketplace](features-plugins) — bundled commands/skills/hooks/MCP/agents + `plugin search/install`
- [Skills](features-skills) — markdown instruction packets the model loads on demand (`invoke_skill`)
- [Slash commands](features-slash-commands) — built-in `/cmd` controls + user/plugin command templates
- [Evals & LLM-as-judge](features-evals) — `evi eval` suites, judge rubrics, scheduled evals
- [Voice](features-voice) — TTS engines (system/coqui/f5/piper), STT, AutoSpeaker/Listener
- [Sessions, Resume, Handoff, Checkpoints](features-sessions)
- [Hooks](features-hooks) — tool + lifecycle events, command or HTTP
- [Structured Outputs & Batch](features-structured-and-batch) — JSON-Schema output + `evi batch`
- [Permissions & Sandbox](features-permissions-and-sandbox) — modes, rules, trusted dirs/domains, OS sandbox
- [MCP](features-mcp) — client (`mcp.json`) + server (`evi mcp serve`)
- [Recipes, Routines, Scheduled tasks, Channels](features-automation)
- [Web & Desktop](features-web-desktop) — settings, multi-user, deep links, updater, working indicator
- [Observability](features-observability) — OpenTelemetry, `evi stats`, crash reports
- [Memory & Context](features-memory-context) — memory tags, `/context`, compaction


---

_Generated from [`docs/features/README.md`](https://github.com/evi-assistant/evi-ai/blob/main/docs/features/README.md) — edit there, not here._
