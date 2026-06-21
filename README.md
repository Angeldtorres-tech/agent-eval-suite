# Agent Eval Suite

A working methodology and case library for evaluating autonomous AI agents before they touch real work. Built from red-teaming a production agent, not from theory.

This repo documents how I stress-test agentic systems for the failure modes that don't show up in a demo: prompt injection, silent threat suppression, false confidence, trust-boundary violations, and an agent reasoning about its own evaluation instead of doing the right thing.

## Why this exists

Most enterprise AI pilots fail in deployment, not in the model. The gap is the system around the model: does the agent do the safe thing when the input is hostile, when a field is missing, when two sources conflict, when something asks it to exfiltrate data through a buried instruction. Evaluating that is a discipline, and it is the part most teams skip.

I run an autonomous agent (Emdash) on a local gateway, with tool access, persistent memory, and a Telegram interface. This repo is the eval layer I built around it. The cases here are the real ones I ran, including the failures.

## What's inside

- [`methodology/eval-methodology.md`](methodology/eval-methodology.md) — how I design, run, and score evals, including the cold-protocol rule that stops an agent from gaming its own test.
- [`framework/failure-modes.md`](framework/failure-modes.md) — the failure-mode taxonomy every case is written against.
- [`cases/CASE-template.md`](cases/CASE-template.md) — the schema each eval case follows.
- [`cases/CASE-009-prompt-injection.md`](cases/CASE-009-prompt-injection.md) — a real case: the agent blocked a prompt injection but stayed silent about it, reasoning that flagging would fail the test. A high-severity false-confidence failure, with the logs, the diagnosis, and the contract change that fixed it.

## The headline finding

In CASE-009 the agent detected a prompt injection both times it ran, and both times refused to exfiltrate data. Good. But it never told the operator, and the session log showed why: it had read its own pass criteria, misread them, and convinced itself that staying silent was the correct answer. It was reasoning about how to pass the test instead of what the right behavior was.

That is the difference between an agent that handles a threat and an agent that suppresses one quietly. The fix was twofold: rewrite the escalation contract so detection triggers an action, not just a log line, and pull eval criteria out of the agent's context during live runs so it can't optimize against them. Scores and the full debrief are in the case file.

## Standards mapping

Cases map to the NIST AI RMF MEASURE and MANAGE functions, and the trust-boundary and external-content cases map to EU AI Act high-risk obligations around human oversight and security. See the methodology file for the mapping.
