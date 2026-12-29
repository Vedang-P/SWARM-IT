# SWARM IT

A reusable agent skill for coordinating parallel agents: split a task into
owned independent assignments, run them concurrently, integrate the actual
results, and verify the outcome.

## Install

Copy the `swarm-it` directory (`SKILL.md`, `references/`, `agents/`) into
your agent's skills directory.

```sh
git clone https://github.com/Vedang-P/SWARM-IT.git
mkdir -p ~/.codex/skills
cp -R SWARM-IT/swarm-it ~/.codex/skills/swarm-it
```

PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME/.codex/skills" | Out-Null
Copy-Item -Recurse SWARM-IT/swarm-it "$HOME/.codex/skills/swarm-it"
```

Skill discovery varies by host. Reinstalling over an existing directory may
merge files; review local customizations first.

## Usage

```text
Swarm it: add account deletion — API guys, UI guys, tests guys.
Integrate and verify it.
```

```text
Zerg it: investigate all three crash reports in parallel, reproduce each,
cite the logs.
```

Triggers: `swarm it`, `zerg it`, `megacook`, `lock in`, `let it cook`,
`$swarm-it`. Prefix `[direct-mode]` to force solo work.

## Pipeline

```text
FRAME → MAP → DISPATCH → STEER → INTEGRATE → VERIFY → DELIVER
```

Stages 1–4 run on the trigger. Stages 5–6 are mandatory gates.

## Structure

- [swarm-it/SKILL.md](swarm-it/SKILL.md)
- [references/planning.md](swarm-it/references/planning.md)
- [references/worker-contracts.md](swarm-it/references/worker-contracts.md)
- [references/integration.md](swarm-it/references/integration.md)
- [references/playbooks.md](swarm-it/references/playbooks.md)
- [agents/](swarm-it/agents/)
