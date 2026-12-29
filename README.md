# SWARM IT

[![Version](https://img.shields.io/badge/version-v0.2.0-blue)](https://github.com/Vedang-P/SWARM-IT/releases)
[![Status](https://img.shields.io/badge/status-NOT__RUN__on__harness-orange)](EVALUATION.md)

**Turn a big task into coordinated parallel work — then bring it home through the gates.**

SWARM IT is a reusable agent skill that divides work along useful
boundaries into job-named teams, runs them concurrently, integrates the
actual results, and verifies the outcome before anyone declares victory.
Inspired by xQc's December 2026 vibe-coding swarms. Built for real
projects, where "the agents are cooking" still has to survive contact with
a test suite. xqcL

```
                         ┌─ car guys (implementation) ─┐
Your goal → coordinator ─┼─ scouts (investigation)      ┼→ INTEGRATE
                         └─ review guys (Devil's Adv.) ─┘        ↓  (gate)
                                          VERIFY (gate) → deliver + process record
```

> **You call the shots. The swarm does the legwork. Nobody skips the gate.**
>
> - **You decide.** "Swarm it" is the order — the coordinator does not
>   re-ask questions you already answered, and does not go solo behind
>   your back either.
> - **It checks its own work.** INTEGRATE and VERIFY are mandatory gates.
>   A team saying "complete" is a claim, not a result.
> - **It pushes back.** A Devil's Advocate reviewer tries to break the
>   integrated build before your users do.
> - **It says what it cannot check.** Read
>   [What SWARM IT cannot tell you](#what-swarm-it-cannot-tell-you) before
>   you trust a "done."

The skill is a coordination protocol, not an agent framework, model,
background daemon, or magical `128 agents` switch. Actual delegation,
concurrency, permissions, pricing, and isolation depend on the host —
and a catchphrase has never once raised a host's real limits.

## Why this exists: the December 2026 saga

Between Dec 8 and Dec 27, 2026, Félix "xQc" Lengyel built video games
live on Twitch/Kick by voice-prompting Claude Code, then Codex — no code
written by hand, thousands of dollars in tokens, peaks above 80,000
concurrent viewers. The clips taught, in public:

- **Dec 8 — parallel job-named sessions work.** One session on cars,
  another on the island/biomes, another on gameplay. One clear job per
  team.
- **Dec 9–12 — shorthand converges.** "Swarm it" ("open up a bunch of
  sub agents and start macrotasking"), "zerg it" (10x effort), "mega
  cook", "lock in". Two words replaced a paragraph — which is why this
  is a named skill, not a prompt you retype.
- **Dec 12–13 — token smashing and no undo.** Spend reported in the
  thousands; ~53 concurrent agents made the PC struggle; Git was still
  being figured out mid-build. Hence: budget caps and undo checkpoints
  *before* dispatch in [planning](swarm-it/references/planning.md).
- **Dec 13 — live-test rejection.** A UE5 snowboarding prototype was
  playtested, rejected, and ordered deleted on stream. Hence the
  [delete/pivot protocol](swarm-it/references/integration.md#the-delete-and-pivot-protocol):
  verdict, inventory, preserve undo, close the teams.
- **Dec 14 — the 128 ceiling.** OpenAI's Codex lead posted settings for
  up to 128 sub-agents with the warning it would destroy usage. No
  source reports 128 agents actually running. A ceiling is a cap, not a
  target.
- **Dec 14 — "fire yourself."** The incumbent agent was made to write
  its own handover for its replacement. Hence the
  [handover contract](swarm-it/references/worker-contracts.md#handover--fire-yourself).
- **Dec 27 — the virtual office.** Cubicles, one per agent. Hence this
  skill's ledger: every team is a row with a job, a state, and evidence —
  or it isn't running.

Sources: [Know Your Meme — Vibe Coding Streams](https://knowyourmeme.com/memes/events/vibe-coding-streams-ai-video-game-coding-livestreams) ·
[Decrypt — rage coding session](https://decrypt.co/385215/xqc-rage-coding-ai-prompt-engineering-officially-dead) ·
[CryptoSlate — 128 agents explained](https://cryptoslate.com/openais-codex-chief-shows-xqc-how-to-put-up-to-128-ai-agents-to-work-on-his-game) ·
[NDTV — virtual office](https://sports.ndtv.com/us/us-streamers/xqc-builds-a-virtual-office-for-his-ai-agents-two-weeks-after-firing-them-on-stream-12518713) ·
[Economic Times — snowboarding prototype deleted](https://economictimes.indiatimes.com/world/us/watch-xqc-tried-to-build-a-snowboarding-game-solely-relying-on-ai-swarms-then-ended-up-deleting-it-after-a-live-test-heres-what-we-know/articleshow/136721936.cms)

## Install

Open your agent in a new session and copy the **`swarm-it` directory**
(`SKILL.md`, `references/`, `agents/`) into its skills directory:

| Where you work | What to do |
|---|---|
| Codex | `cp -R SWARM-IT/swarm-it ~/.codex/skills/swarm-it`, refresh skill discovery |
| Claude Code / OpenCode / other `SKILL.md` hosts | Copy `swarm-it/` into that host's skills directory per its docs, then restart/refresh discovery |
| Any host without delegation | The skill still applies: it will work directly, batch independent calls, and say plainly that no swarm ran |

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

Then, in a new session:

> **Swarm it:** build this feature. API guys, UI guys, tests guys — one
> job per team. Integrate it, pass the verify gate, show me the evidence.

Skill discovery and invocation vary by host; consult the host's docs for
actual support. Reinstalling over an existing directory may merge files —
review local customizations first.

## What is inside

One skill, staged like the academic pipelines it is styled after:

| Skill | What it does | Try saying |
|---|---|---|
| **SWARM IT** v0.2.0 | Frames the job, maps job-named teams + ownership, dispatches in parallel, steers, then runs mandatory INTEGRATE and VERIFY gates before delivering a process record. 6 modes (`solo`, `implement`, `investigate`, `review`, `hybrid`, `zerg`/`megacook` effort postures). | "Swarm it: …" · "Zerg these three crash reports" · "Mega cook this feature" · `[direct-mode] just fix the typo` |

```text
FRAME → MAP → DISPATCH → STEER → INTEGRATE (gate) → VERIFY (gate) → DELIVER
```

Stages 1–4 launch on your trigger word alone. Stages 5–6 cannot be
skipped by anyone, including a coordinator having a very good day.

### Modes

| Your situation | Mode |
|---|---|
| One typo / small coupled fix | `solo` — work directly, verify the diff |
| Feature across independent components | `implement` |
| Independent questions / crash reports | `investigate` |
| Review a diff, diagnose an incident | `review` (includes live playtest playbook) |
| Build + research + review mixed | `hybrid` |
| Maximum useful effort within real host/budget caps | `zerg` / `megacook` postures on any mode |

## What SWARM IT cannot tell you

- **It does not prove the swarm happened.** This is instructions an agent
  follows. Workers actually running, overlapping, and staying in caps is
  visible only in the host trace. Demand it.
- **It does not prove speed.** No agent count, spend, or elapsed time is
  a speedup without measurement. The saga's failure side — teams stepping
  on each other, meters in the thousands, a struggling PC — is what
  unmeasured parallelism looks like.
- **A ceiling is not a run.** "128 agents" was a posted config maximum
  with a usage warning. This skill never reports a catchphrase ("10x",
  "a ton of them") as a measured capacity.
- **Self-playtest is not verification.** "I played my own build" is a
  lead to reproduce at the VERIFY gate.
- **Gate PASS ≠ production readiness.** Stage 6 runs the checks the task
  defines — not load, security, or user acceptance unless scoped in.

Full limits: [`swarm-it/SKILL.md`](swarm-it/SKILL.md#what-swarm-it-cannot-tell-you).

## Performance and cost

There is no honest fixed price for a swarm: cost follows fan-out, context
duplication, host pricing, and how much scrap integration has to redo.
What is known from December 2026: spend reached thousands of dollars on
single streams, a 128-agent ceiling came with an explicit "will destroy
your usage" warning, and ~53 concurrent agents strained the host. SWARM
IT's countermeasures are procedural — state caps before `zerg`, smallest
sufficient team, focused briefs, stop adding agents when integration is
the bottleneck — not guarantees. If your host exposes usage, the Stage 7
record reports it; if not, it says so.

## Example output

Every run closes with a process record in [`SKILL.md`](swarm-it/SKILL.md#deliverable-stage-7-process-record):

```text
SWARM IT — <task>  (mode: implement, effort: swarm)
Teams: API guys ×1, UI guys ×1, tests guys ×1, caps: slots=<host>, budget=<cap>
Landed: <diffs that passed INTEGRATE>
Verified: <checks + actual results> · Devil's Advocate: <findings or none survived>
Failed / unverified: <explicit gaps — "none" only if true>
Ledger: <final states; completed ≠ integrated ≠ verified>
```

## Documentation

- [Skill entry point](swarm-it/SKILL.md) — routing core, triggers, pipeline stages, agent team, modes, limits
- [Planning, task graphs, scheduling, ledger, token cost](swarm-it/references/planning.md)
- [Worker briefs, handoff contracts, fire-yourself handover](swarm-it/references/worker-contracts.md)
- [Shared workspaces, INTEGRATE gate, delete/pivot protocol, recovery](swarm-it/references/integration.md)
- [Implementation, research, review, playtest, hybrid, pivot playbooks](swarm-it/references/playbooks.md)
- [Agent roles](swarm-it/agents/swarm_coordinator_agent.md) — [coordinator](swarm-it/agents/swarm_coordinator_agent.md) · [job-team worker](swarm-it/agents/job_team_worker_agent.md) · [Devil's Advocate](swarm-it/agents/devils_advocate_reviewer_agent.md) · [integration verifier](swarm-it/agents/integration_verifier_agent.md)
- [Behavioral evaluation plan and results](EVALUATION.md) — P1–P11 + X1–X5, all **NOT_RUN** for v0.2.0

## Design choices

- **Actual parallelism:** when delegation is available and allowed, the
  coordinator launches ready teams rather than only describing a plan.
- **Bounded ownership:** one job per team; nonoverlapping mutable scope
  or read-only assignments.
- **Dependency-aware scheduling:** ready work starts as slots open;
  dependent work waits on named inputs, not on unrelated teams.
- **Integration is first-class:** finished tasks are not integrated or
  verified until the gates say so.
- **Honest fallback:** no usable delegation → work directly and state it.
  Never fake a swarm.
- **Host and user authority first:** no permission, budget, or config
  overrides. Ever.

## Skill structure and changelog

Style and structure are modeled on the academic research skill pipelines
in starred repositories —
[Academic Research Skills](https://github.com/Imbad0202/academic-research-skills)
(routed stages, mandatory integrity gates, agent-team/mode tables,
"what it cannot tell you") and
[RStack](https://github.com/sunnnybala/Rstack) (research-pipeline skills
such as `/experiment`) — itself drawing earlier on
[Superpowers](https://github.com/obra/superpowers) for delegation/handoffs,
[GSD](https://github.com/open-gsd/gsd-core) for dependency-aware execution,
and [Impeccable](https://github.com/pbakaus/impeccable) for a focused entry
point with routed playbooks. SWARM IT implements its own instructions and
remains independent of those projects; no code or text is copied from them.

### v0.2.0 (2026-12-28)

Full restyle in the academic-pipeline mold with the xQc saga as operating
doctrine: versioned metadata frontmatter, routing core with
`[direct-mode]` escape hatch and fast lane, mandatory INTEGRATE/VERIFY
gates, job-named agent team with role files, mode-selection spectrum,
token-ceiling and undo-checkpoint rules, fire-yourself handover, live
playtest and delete/pivot playbooks, "cannot tell you" limits, and
X1–X5 saga failure-mode evaluations (all NOT_RUN). Prior releases:
v0.1.x (2026-12-28) — initial protocol; see git history.

## Verification

Structure can be checked with the [Codex skill creator
validator](https://github.com/openai/skills). The
[evaluation plan](EVALUATION.md) describes scenarios for an actual
multi-agent harness; packaging checks alone do not demonstrate
multi-agent behavior. **v0.2.0 has not been run against a harness.**
