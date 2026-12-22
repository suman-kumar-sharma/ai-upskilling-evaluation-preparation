# Module 3 — Multi-agent development and orchestration (required)

## Orchestrator-worker pattern
The orchestrator decomposes a task, selects workers, passes bounded context, collects results and decides the next step. Workers specialize in a defined responsibility.

## LangGraph concepts
- State: structured data shared across nodes.
- Node: a function or agent step that reads and updates state.
- Edge: control flow between nodes.
- Conditional edge: routes based on state or a decision.
- Checkpoint: persists state so a workflow can resume.
- Human-in-the-loop: pauses at a checkpoint for a human decision.

## Reliability patterns
Use explicit state schemas, bounded retries, timeouts, typed errors, fallback paths and traceable handoffs. Avoid unbounded loops and shared mutable state without ownership.

## Practical exercise
Build an incident workflow with planner, diagnostic worker and resolution worker. Inject malformed input, a tool timeout and a missing knowledge source. Record the outcome of each.

## Revision prompts
- What context must be included in a handoff?
- How does checkpointing help human approval?
- What should happen when a worker fails?
