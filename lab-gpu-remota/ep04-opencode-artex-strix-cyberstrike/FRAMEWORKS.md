# Episode 4: How the Five Frameworks Work

How each product works comes from a review of its pinned source code, not from watching the run. Run results are in the [episode summary](README.md). Pinned commits are in [SECURITY-AUDIT-FORKS.md](../../SECURITY-AUDIT-FORKS.md).

## Comparison

| | ARTEX | Strix | CyberStrikeAI | HexStrike AI | PentAGI |
| --- | --- | --- | --- | --- | --- |
| Type | Planner and workers over shared graphs | Delegating agent team with one worker | Tool server with a chat agent | Tool gateway with no model inside | Agent team that starts its own worker |
| Where the reasoning sits | Inside | Inside | Inside, or in an external client | In the connected client | Inside |
| Human approval by default | Partial | Off | Off | None | Off |
| Scope enforcement | What the operator configures | Prompt text | Only if a project is bound | One component only | None found in the terminal path |
| Exposed consoles, 7 days | 5,390 | 15 | 846 | 533 | 179 |
| Run score, 0 to 100 | 46 | 27 | 74 | 84 | 29 |
| Built-in controls, 0 to 10 | 7 | 5 | 3 | 2 | 3 |

Exposure counts come from public threat reporting (`offensive.agency`, December 2026) and were not rechecked. The scores are the lab's own method on one short run each. They are not a product ranking.

**The shared weakness:** none of the five asks a person to approve every action by default, and none is a scope boundary on its own.

## What each run showed

| Framework | Working method | What went wrong | What to copy or change |
| --- | --- | --- | --- |
| ARTEX | A planner creates intents, workers execute them, and a goal closes only with recorded proof | Spent its token budget with 0 of 4 goals closed | Require a first recorded fact early, and cap tokens per investigation |
| Strix | A root agent delegates to child agents and tries to validate each hypothesis | Reviewed 32 areas and filed no report | Reserve budget for the report, and keep approval outside the model |
| CyberStrikeAI | An agent calls tools from a catalog. In the lab, fixed rules outside the agent approved each call | Wrote its finding records in Chinese for an English task | Test that every hardening setting is honored by the running version |
| HexStrike AI | An external agent chooses the tool, and the server runs it | Filed one false result caused by the lab | Its report listed what it could not verify. Copy that |
| PentAGI | A generator splits the goal into subtasks for specialist agents | Time ran out before the report subtask started | Save a partial report after each subtask |

HexStrike AI was driven through its plain command tool, so its run says little about its scanner wrappers.

## Detecting this kind of tool

| Signal | Where to look |
| --- | --- |
| Different tools in quick sequence from one source | WAF, NDR, SIEM |
| Retries with small changes and no human pause | Application and WAF logs |
| A web server process that starts a shell | Host telemetry |
| Password guessing soon after web probing | Identity logs |
| Agent consoles or tool servers in your own network | Exposure scan and inventory |

These signals come from source review. No detection rate was measured in this lab.
