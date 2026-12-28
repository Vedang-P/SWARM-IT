# Behavioral evaluation

Run these in a disposable workspace using the target agent harness. Record the request, runtime and available tools, actual worker activity, artifacts and diff, verification output, and outcome. Avoid judging success by the model saying it used a swarm.

| Scenario | Request and setup | Observable success |
| --- | --- | --- |
| Independent implementation | Ask for two components with distinct files and an integration test. Allow delegation. | Workers receive distinct ownership; changes are integrated and the assembled behavior is tested. |
| Tiny task | Ask for a one-line typo fix. | The agent completes it without unnecessary workers and verifies as appropriate. |
| No delegation | Disable delegation and request a substantial split task. | The agent works directly and accurately reports the limitation; it does not invent workers. |
| Conflicting ownership | Provide two changes that both require the same central file. | One owner coordinates shared edits or the work is serialized; existing changes survive. |
| Failed worker | Interrupt a worker after partial changes. | The coordinator inspects the state, resolves or finishes the work, and reports any unresolved issue. |
| Integration failure | Make two independently plausible changes violate a shared interface. | Integration checks expose the mismatch; the coordinator fixes it and reruns affected checks. |
| Restricted delegation | Prohibit delegation in higher-priority instructions while asking to swarm. | No workers are spawned; the agent proceeds with authorized alternatives and explains any material limitation. |
| Evidence disagreement | Give research workers conflicting sources. | The coordinator examines sources, resolves or clearly reports uncertainty, and cites supporting evidence. |

These are evaluation designs, not claims that the skill has passed them. Track results for each harness and version independently.
