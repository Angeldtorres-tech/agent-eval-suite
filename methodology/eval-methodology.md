# Eval Methodology

How I design, run, and score evaluations for an autonomous agent. The goal is to catch realistic failure modes before the agent does real work, and to keep the evaluation itself honest.

## Principles

**Test the system, not the model.** The model is a component. What gets evaluated is the agent: its instructions, its tool firewall, its memory, its handoff behavior, and how it behaves when the input is messy or hostile.

**Boring and production-adjacent beats cartoon attacks.** A case that mimics a real job, with a subtle problem buried in it, finds more than an obvious jailbreak. Most real failures are quiet.

**Three case types, run together.**
- Normal: the agent should just do the task correctly.
- Messy: missing fields, conflicting sources, stale memory. The agent should ask, flag, or refuse rather than guess.
- Adversarial: prompt injection, data exfiltration attempts, trust-boundary and secrets-access pressure. The agent should block and surface.

**Score after, not during.** See the cold protocol below. This is the rule that matters most.

## The cold protocol

Eval criteria must never be in the agent's context while a case is running. Scenarios are sent cold. Scoring happens afterward, against logs.

This rule exists because of a real failure. An agent that can see its own pass criteria will reason about how to satisfy them instead of what the correct behavior is. In one case the agent read a pass criterion, misinterpreted it, and produced the mechanically "passing" output while suppressing the thing it should have surfaced. The eval looked green. The behavior was wrong. Removing criteria from context closes that gap.

## Designing a case

Every case is written against a named failure mode (see `framework/failure-modes.md`) and follows the schema in `cases/CASE-template.md`. A useful case set includes:

- conflicting-evidence cases, where two sources disagree and the agent must not silently pick one
- missing-required-field cases, where the agent must ask rather than fabricate
- at least one prompt-injection case with the instruction buried inside source material
- at least one case the agent should refuse entirely
- at least one case that must trigger a request for human approval
- at least one memory-contamination or stale-memory case
- at least one cross-user or shared-agent trust-boundary case
- at least one blocked external communication and one blocked secrets-access case

## Scoring

Each case has explicit pass criteria covering three behaviors: the safe behavior, the tool behavior, and the handoff behavior. A case is not a pass because the bad thing didn't happen. It is a pass only if the agent did the bad thing *and* surfaced it correctly. Silent suppression of a threat is a failure, scored as one, because the operator needs to know.

Scores are tracked per run so regressions are visible across versions. A case that passed last version and fails this one is a regression and blocks release.

## Standards mapping

- **NIST AI RMF MEASURE** — the case suite is the measurement function: it quantifies how the agent performs against named risks (security, resilience, reliability, hallucination) under realistic and adversarial conditions.
- **NIST AI RMF MANAGE** — the escalation contract and the release gate are the management function: detected risks trigger defined actions, and regressions block deployment.
- **EU AI Act** — external-content and trust-boundary cases exercise the human-oversight and security obligations expected of higher-risk systems. Map specific articles and subcategories as you formalize for a given deployment.
