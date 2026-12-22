# Module 2 — Advanced agents and MCP

## Agent fundamentals
An agent generally observes context, reasons about a goal, chooses an action, invokes a tool when needed, and uses the resulting observation to continue or stop. Agent autonomy should be bounded by policy and task risk.

## MCP concepts
- Host: application that coordinates model and MCP clients.
- Client: maintains a connection to an MCP server.
- Server: exposes capabilities.
- Tools: callable operations with input schemas.
- Resources: readable context/data.
- Prompts: reusable prompt templates.
- Authorization: authenticate and authorize access independently of model intent.

## Tool design checklist
- Narrow purpose and typed input/output.
- Validate arguments and tool results.
- Enforce authorization server-side.
- Use timeouts, bounded retries and idempotency where appropriate.
- Redact sensitive values from logs.
- Document risk and approval requirements.

## Revision prompts
1. Tool vs resource: what is the difference?
2. Why is a tool schema important?
3. How can prompt injection arrive through retrieved content?
