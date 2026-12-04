# Sanjith Rajesh

I build AI tools for workflows that cannot afford to be wrong twice, and I measure them before I trust them.
Looking for forward deployed, applied AI, and full-stack roles. [LinkedIn](https://www.linkedin.com/in/sanjith-rajesh-191640183)

| Project | What it proves | Read first |
|---|---|---|
| [contract-compliance-reviewer](https://github.com/sssanjithrajesh/contract-compliance-reviewer) | Cite the clause or say "not found." Hallucinated clauses fell from 61% (keyword baseline) to 3% on 120 CUAD cases. | [`pipeline.py`](https://github.com/sssanjithrajesh/contract-compliance-reviewer/blob/main/src/reviewer/pipeline.py) |
| [support-ops-agent](https://github.com/sssanjithrajesh/support-ops-agent) | Ticket triage that cannot double-post, even when the sandbox applies a write and then returns 500. 0 unsafe auto-sends across 12 guarded cases. | [`decision.py`](https://github.com/sssanjithrajesh/support-ops-agent/blob/main/src/soa/decision.py) |
| [enterprise-mcp-hub](https://github.com/sssanjithrajesh/enterprise-mcp-hub) | The model cannot choose its own privilege: role allow-lists, hidden columns, a read-only warehouse. [Live demo](https://enterprise-mcp-hub-wvyk.onrender.com/) (about a minute to wake if it has been idle). | [`policy.py`](https://github.com/sssanjithrajesh/enterprise-mcp-hub/blob/main/src/emh/policy.py) |
| [legacy-test-writer](https://github.com/sssanjithrajesh/legacy-test-writer) | Characterization tests for 2004-era Java that fail when the next release hides a public API. | [`probe.py`](https://github.com/sssanjithrajesh/legacy-test-writer/blob/main/src/ltw/probe.py) |

How I work: every repo has an eval gate in CI that fails the build on a regression
([shared runner](https://github.com/sssanjithrajesh/shared-eval-and-deploy)), and every README says what the project is not.
All four run locally against sandboxes and public datasets; none is a live customer deployment.

Python · FastAPI · PostgreSQL / SQLite · TypeScript · Java · GitHub Actions · MCP
