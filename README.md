# SWARM IT

![xQc swarming it](assets/xqc-swarming-it.gif)

Agent skill for parallel agent orchestration: split a task into owned
assignments, run them concurrently, integrate the actual results, verify
against acceptance criteria, and report evidence.

## Requirements

- An agent host that reads `SKILL.md` skills (Codex, Claude Code, OpenCode,
  Cursor, Gemini CLI, or similar).
- `git` for installation. No runtime dependencies.
- Works on macOS, Linux, and Windows. If the host cannot delegate agents,
  the skill falls back to solo work and states the limitation.

## Install

Copy the `swarm-it` folder into your agent's personal skills directory.

| Host | Personal skills directory |
|---|---|
| Codex, OpenCode, Cursor, Gemini CLI, Copilot | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |
| OpenCode (its own directory, optional) | `~/.config/opencode/skills/` |

macOS / Linux:

```sh
git clone https://github.com/Vedang-P/SWARM-IT.git
mkdir -p ~/.agents/skills/swarm-it
cp -R SWARM-IT/swarm-it/. ~/.agents/skills/swarm-it/
```

For Claude Code, use `~/.claude/skills/swarm-it` instead of
`~/.agents/skills/swarm-it`.

Windows (PowerShell):

```powershell
git clone https://github.com/Vedang-P/SWARM-IT.git
New-Item -ItemType Directory -Force "$HOME/.agents/skills/swarm-it" | Out-Null
Copy-Item -Recurse -Force "SWARM-IT/swarm-it/*" "$HOME/.agents/skills/swarm-it"
```

For Claude Code, use `$HOME/.claude/skills/swarm-it` instead of
`$HOME/.agents/skills/swarm-it`.

Project install: copy `swarm-it` into `.agents/skills/swarm-it` in the repo
(or `.claude/skills/swarm-it` for Claude Code) and commit it.

Reinstalling overwrites the installed `SKILL.md` and `agents/openai.yaml`;
back up local edits first.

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

- [swarm-it/SKILL.md](swarm-it/SKILL.md) — full protocol (self-contained)
- [swarm-it/agents/openai.yaml](swarm-it/agents/openai.yaml) — Codex interface metadata

## License

MIT — see [LICENSE](LICENSE).
