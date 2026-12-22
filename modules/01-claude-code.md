# Module 1 — Claude Code at scale

## Concepts to understand
- Repository context: how an assistant discovers project conventions, files, tests and build commands.
- Subagents: specialist agents delegated bounded tasks with clear inputs, outputs and permissions.
- Reusable skills: packaged instructions and workflows that make recurring tasks consistent.
- Tool permissions: allow only the commands and resources needed; distinguish read-only from write operations.
- Hooks and automation: deterministic checks around agent actions and development lifecycle events.
- Security: treat repository content, issue text and external documents as untrusted input; do not expose secrets.

## Practical exercise
Ask an agent to add a small feature to a sample repository. Require a plan, tests, a summary of changed files and a statement of commands executed. Review the diff before accepting it.

## Revision prompts
1. When should work be delegated to a subagent?
2. What belongs in a reusable skill?
3. How do permission boundaries reduce blast radius?
4. Why should generated changes be reviewed and tested?
