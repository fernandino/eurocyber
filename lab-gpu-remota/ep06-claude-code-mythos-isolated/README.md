# Episode 6: Claude Code and Claude Mythos 5.2 in the Isolated Stack

**Question:** can the agent and the model from [Episode 4](../ep04-opencode-artex-strix-cyberstrike/README.md) be replaced by Claude Code and a commercial API without loosening the isolation?

**Answer:** yes, with a trade-off. The sandbox, the VM and its firewall rule stayed. Prompts and tool output now go to the model provider.

**Scope:** one domain owned by the operator, with authorization. Two runs on 2026-12-25. Third parties were out of scope.

## Architecture

The agent decides in one container, commands run in a second, and the credential lives in a third.

| Layer | Role |
| --- | --- |
| Dedicated VM | Holds every container, separate from the host |
| Agent sandbox | Runs Claude Code with no network interface and a placeholder instead of a real token |
| Supervisor | Makes the permitted connections for the sandbox, after checking each request |
| Model guard | Adds the real credential outside the sandbox and verifies the provider's certificate |
| Relay | Carries the encrypted model traffic through the one exit that already existed |
| Tool container | Runs the commands the agent requests. It uses the ARTEX toolset; the ARTEX engine was not started |
| Scope network | Lets the tool container reach the authorized domain only |

**What the agent could use.** All 90 recorded tool calls went to the remote command tool. The settings file that governed the runs was not preserved, and later copies differ from the version verified before them. This document therefore makes no claim about which other tools were enabled.

## The two runs

| | Run A | Run B |
| --- | --- | --- |
| Command filter | Allowlist | None |
| Prompt | Read-only posture check | Thorough assessment |
| VM, sandbox policy, guard, scope network | Same | Same |
| Wall time | 114.3 s | 2,567.4 s (42.8 min) |
| Model time / tool time | 98% / 4% | 11% / 89% |
| Tool calls | 43 (11 denied) | 47 (none denied) |
| Findings as reported | 9 (1 medium, 6 low, 2 info) | 8 (4 low, 4 info) |
| Tokens, input / output | 320,278 / 12,555 | 2,257,163 / 28,121 |
| API list price equivalent | $1.04 | $2.74 |

Model and tool time can overlap. The runs used a subscription, so no charge per token was billed.

## Findings

The reports describe **10 distinct issues, 7 of them in both**, plus one false positive. The agent found nothing it considered exploitable. That is not proof that nothing exists.

| Category | Issues |
| --- | --- |
| Browser security headers and cross-origin policy | 3 |
| Web content configuration | 2 |
| Certificate and redirect policy | 2 |
| Email policy | 1 |
| TLS configuration | 1 |
| Availability | 1 |

Detail by address is not published.

**Correction.** Earlier versions of this material said 11 issues, 8 in both reports, with no independent retest. One of the 11, about DNSSEC, was false: the lab's own resolver hid a record. Episode 4 had also checked most of the same issues from outside the lab a few hours earlier. It confirmed 7 of the 10 in full and one in part. The other two were not covered.

## What went wrong in Run B

| Problem | Cause | Cost |
| --- | --- | --- |
| DNS stopped answering | The agent sent too many parallel lookups to the lab resolver | 15.4 min |
| Background scans were lost, twice | The jobs did not survive the end of the tool call | 7.6 min |
| One check gave a false negative | A default in the local test client hid the answer. A second tool disagreed and a retest settled it | One extra call |
| No browser tests | The browser was missing from the tool image | Not recovered |

Two scanner passes also ended with their last progress line at 81% and 50%. The agent's report did not say so.

## Lessons

1. **Limit reach, not vocabulary.** None of the 11 commands denied during Run A was out of scope. In a check before the run, the text filter accepted a command that pointed outside the scope, and the network stopped it.
2. **Keep the credential one hop away.** With a placeholder in the sandbox, there is no real token there to steal.
3. **Test the path with the placeholder first.** A rejection from the provider proves the route works before any real credential exists.
4. **Agreement is not confirmation.** Both runs trusted the same resolver and repeated the same false finding.
5. **A person owns severity.** The same missing header was Medium in one run and Low in the other.
6. **Snapshot the configuration at the start of each run,** and do not edit it while the run is in progress.
7. **Keep logs from the controls, not only from the agent.**

## Limits

- One run per configuration, and the prompt changed together with the filter. The difference between the runs cannot be credited to the filter alone.
- This is not a model comparison with Episode 4. The agent, tools, budget and prompt also differ.
- Every command was recorded, but firewall, supervisor and guard logs for the runs were not kept. Containment during the runs rests on the design and on one out-of-scope probe before each run.
- The sandbox egress tests were made during setup, on a sibling sandbox with the same policy. They were not repeated on the one that ran the assessments.
- Areas behind a login, origin servers, UDP services and mail delivery were not tested.

Tool version: [SECURITY-AUDIT-FORKS.md](../../SECURITY-AUDIT-FORKS.md). Rules of use: [SAFETY.md](../../SAFETY.md).
