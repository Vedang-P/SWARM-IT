# SWARM IT

**Turn a big task into coordinated parallel work, then bring it home.**

A reusable agent skill for dividing work along useful boundaries, dispatching clear assignments, integrating results, and verifying the outcome. Inspired by xQc's swarms. Built for real projects. xqcL

```
                         ┌─ implementation ─┐
Your goal → coordinator ─┼─ investigation ──┼→ integrate → verify → deliver
                         └─ independent review ┘
```

The skill gives a coding agent a concrete coordination protocol. It is not an agent framework, model, background daemon, or magical `128 agents` switch. Actual delegation, concurrency, permissions, pricing, and isolation depend on the host.

## Quick start

1. Clone the repository:

   ```sh
   git clone https://github.com/Vedang-P/SWARM-IT.git
   ```

2. Copy the **`swarm-it` directory**, including `SKILL.md`, `references/`, and `agents/`, into your agent's skills directory. For Codex, a typical location is `~/.codex/skills/swarm-it`. Refresh or restart skill discovery as required by your host.

   ```sh
   mkdir -p ~/.codex/skills
   cp -R SWARM-IT/swarm-it ~/.codex/skills/swarm-it
   ```

   PowerShell:

   ```powershell
   New-Item -ItemType Directory -Force "$HOME/.codex/skills" | Out-Null
   Copy-Item -Recurse SWARM-IT/swarm-it "$HOME/.codex/skills/swarm-it"
   ```

3. Invoke it in a new agent session:

   > Use `$swarm-it` to build this feature. Split independent components among agents, integrate the work, and verify the result.

Skill discovery and invocation vary between hosts. Other agents that support `SKILL.md` can use the same directory through their own installation mechanism; consult that host's documentation for actual support. Reinstalling into an existing directory may merge files: review local customizations first.

## What happens when you swarm

1. **Frame:** establish the outcome, constraints, existing project state, and what success looks like.
2. **Map:** identify independent work, shared resources, dependencies, and the critical path.
3. **Launch:** give workers specific deliverables and ownership, then do distinct work while they run.
4. **Steer:** process results and dispatch newly unblocked work as capacity becomes available.
5. **Integrate:** inspect actual changes and reconcile interfaces, conflicts, and unfinished work.
6. **Verify:** test the combined result and report the evidence and any remaining limitations.

Swarming is adaptive. A small typo can be done directly. A large task can use multiple batches, with each downstream assignment launched when its dependencies are ready. There is no promised agent count or speedup.

## Examples

**Build:** “Swarm this feature. Give the API and UI separate ownership, integrate them against a shared contract, and test the flow.”

**Investigate:** “Swarm these three independent crash reports. Find reproducible causes and cite the relevant logs and code.”

**Research:** “Swarm this question across primary sources. Compare the evidence, resolve disagreements, and cite the result.”

**Review:** “Swarm a correctness and regression review of this diff. Give concrete triggers and verify findings before reporting.”

**Constrained run:** “Use at most three workers, don't change configuration, and keep all work local.”

## Design choices

- **Actual parallelism:** when delegation is available and allowed, the coordinator starts useful independent work rather than only describing a plan.
- **Bounded ownership:** workers get specific deliverables, constraints, and either nonoverlapping mutable scope or read-only assignments.
- **Dependency-aware scheduling:** ready work starts as slots open; dependent tasks wait for their inputs.
- **Integration is first-class:** finished worker tasks are not assumed to be integrated or verified.
- **Honest fallback:** when the host cannot delegate or prohibits it, the agent works directly and states the limitation when material.
- **Host and user authority first:** the skill cannot override permissions, runtime policy, user budgets, or tool limits. It does not silently change global settings.

## Documentation

- [Skill entry point](swarm-it/SKILL.md)
- [Planning, task graphs, scheduling, and ledger](swarm-it/references/planning.md)
- [Worker briefs and handoff contracts](swarm-it/references/worker-contracts.md)
- [Shared workspaces, integration, and recovery](swarm-it/references/integration.md)
- [Implementation, research, and review playbooks](swarm-it/references/playbooks.md)
- [Behavioral evaluation plan and results](EVALUATION.md)

## Inspiration and scope

This redesign draws on ideas observed in starred repositories: [Superpowers](https://github.com/obra/superpowers) for concrete delegation and worker handoffs, [GSD](https://github.com/open-gsd/gsd-core) for dependency-aware execution, and [Impeccable](https://github.com/pbakaus/impeccable) for a focused entry point with routed playbooks. SWARM IT implements its own instructions and remains independent of those projects.

## Verification

The skill structure can be checked with the [Codex skill creator validator](https://github.com/openai/skills). The repository's [evaluation plan](EVALUATION.md) describes scenarios to run against an actual agent harness; packaging checks alone do not demonstrate multi-agent behavior.
