# Module 5 — Reliability, evaluation and safety

## Evaluation
Create a fixed, representative task set with expected outcomes and measurable criteria. Measure end-to-end task success, correctness, latency, cost and failure behavior. Include happy paths, edge cases and adversarial inputs.

## Observability
Traces show workflow spans, agent steps, tool calls, timing and outcomes. Keep at least five representative traces for the capstone. Redact secrets and personal data.

## Safety
- Prompt injection: untrusted input attempts to override intended instructions.
- Sensitive information disclosure: data leaks through prompts, outputs or traces.
- Excessive agency: an agent has more autonomy or permissions than needed.
- Insecure tool use: tools lack validation or authorization.
- Overreliance: users trust unsupported output without verification.

## Controls
Least privilege, allowlists, human approval for consequential actions, audit trails, validation, safe defaults, rate limits and clear user-facing uncertainty.

## Revision prompts
- Why measure task success rather than tool success alone?
- What belongs in a governance action-risk matrix?
- What does fail-closed behavior mean?
