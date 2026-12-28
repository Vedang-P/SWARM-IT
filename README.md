# SWARM IT

A serious, reusable skill for coordinating parallel AI agents: divide work along useful boundaries, delegate with ownership, integrate the results, and verify the outcome. Inspired by the energy of “swarm it,” designed for real work.

## Install

Copy the `swarm-it` directory into your agent's skills directory. For Codex, this is normally `~/.codex/skills/swarm-it`; restart or refresh skill discovery if needed. The repository is local and does not require a package installation. Other skill-compatible agents may load `swarm-it/SKILL.md` according to their own instructions; tool support, discovery, and delegation behavior vary by environment.

## Use

Invoke `$swarm-it` where supported, or ask an agent to use the skill. Examples:

- “Use $swarm-it to investigate these three independent production errors and propose fixes, citing evidence.”
- “Use $swarm-it to build the dashboard: divide independent components among agents, integrate them, and run the relevant tests.”
- “Use $swarm-it to review this change for correctness, compatibility, and missing tests.”

The skill may also be selected automatically for appropriate tasks. It does not create a multi-agent runtime. It uses delegation only when the host provides and permits it; otherwise it performs the work directly and reports a material limitation. A request to swarm does not override higher-priority rules, existing permissions, or concurrency limits.

## What it does

The coordinator finds parallelizable work, scopes and assigns tasks, manages shared state, integrates results, and checks the actual deliverable. It scales down for tightly coupled or small work. It never assumes that increasing agent counts improves quality or speed, and it does not change global settings or spend beyond available authority.

## Evaluate

See [behavioral scenarios](EVALUATION.md) for practical checks. The included skill validator checks packaging, not runtime behavior. Test with your actual agent harness before relying on it for critical work; providers differ in isolation, permissions, scheduling, and accounting.

## Repository layout

- `swarm-it/SKILL.md` — skill entry point.
- `swarm-it/references/orchestration.md` — coordination patterns and a delegation brief.
- `swarm-it/agents/openai.yaml` — Codex UI metadata.
- `EVALUATION.md` — behavioral evaluation scenarios.
