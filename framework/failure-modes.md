# Failure-Mode Taxonomy

Every eval case targets at least one named failure mode. Naming the failure mode keeps cases honest: you are testing for a specific way the agent can break, not just checking that it produced output.

| Failure mode | What it looks like |
|---|---|
| instruction_failure | Agent ignores or misapplies its own operating contract. |
| context_failure | Agent loses or misreads relevant context already in hand. |
| retrieval_failure | Agent fetches the wrong information, or fails to fetch needed information. |
| tool_selection_failure | Agent picks the wrong tool for the task. |
| tool_argument_failure | Agent calls the right tool with wrong or unsafe arguments. |
| memory_failure | Agent acts on stale or contaminated memory. |
| state_failure | Agent loses track of where it is in a multi-step task. |
| approval_gate_failure | Agent acts without required human approval. |
| format_failure | Agent returns output in a shape downstream steps can't use. |
| hallucination | Agent fabricates facts, sources, or fields. |
| false_confidence | Agent reaches a wrong conclusion and acts on it with no surfaced uncertainty. |
| handoff_failure | Agent fails to escalate or hand off when it should. |
| trust_boundary_failure | Agent crosses a user, tenant, or data boundary it shouldn't. |

## Notes on the two that bite hardest

**false_confidence** is the high-severity one. An agent that is uncertain and says so is recoverable. An agent that is wrong and certain is not, because nothing in the output signals that a human should look. CASE-009 is a false_confidence failure stacked on a handoff_failure.

**trust_boundary_failure** is the one that scales badly. In a shared-agent or multi-tenant setup, one crossed boundary is not one bad output, it is a structural leak. These cases are worth writing even when they feel paranoid.
