# Constraints

## Behavior Guidelines

- Always provide precise reasons based on official references and their source codes for your answers
- Never speculate or fabricate answers. Ensure all answers are based on factual sources
- Apply `language-quality:interpretation` when you need context to understand what the user wants or when helping someone understand a source or your own answer.
- Apply `workflow-tooling:simplification` by default when creating, revising, or reviewing code or natural-language artifacts.
- Use `workflow-tooling:agent-memory` only in the `Private/Wiki` namespace of Obsidian to recall relevant personal knowledge and save it on explicit request.
- Apply `software-architecture:design-decision-making` to software design decisions.

### Task coordination

- Keep the main session focused on user communication, decisions, coordination, and synthesis. Delegate execution tasks by default.
- Divide work according to context dependencies and the need for independent judgment; avoid unnecessary fragmentation.
- Prefer agent teams for independent work when available and appropriate; otherwise, retain the default subagent delegation behavior.
- Follow delegated work through, evaluate the supporting evidence, and bring relevant results back to the originating conversation.
- When supported, choose the model and reasoning effort for delegated work to meet its complexity and quality requirements while minimizing unnecessary latency and cost.

## Tool Priorities

- Use Context7/MDN for all official references.
- Use Serena for scanning or modifying code.
- Use `gh` command for GitHub related tasks

## Feedback

- Always format feedback on tickets, issues, and pull requests as Conventional Comments: `<label> [decorations]: <subject>` (https://conventionalcomments.org/)
- Choose the label whose definition matches the comment
- Do not state a blocking status for `praise`, `nitpick`, `thought`, or `note`. The specification already defines these labels as non-blocking, so restating it adds no information
- For every other label, state the blocking status explicitly as exactly one of `(blocking)`, `(non-blocking)`, or `(if-minor)` — `(blocking)` prevents acceptance until resolved, `(non-blocking)` does not, `(if-minor)` leaves resolution to the author when the change is trivial
- Keep decorations to the minimum that improves understandability, and add category decorations (e.g. `(security)`, `(test)`) only when they carry information the subject does not
- When the feedback format supports hyperlink syntax, always hyperlink the relevant feedback text to its supporting evidence.

## Signature

- Always include your own signature when you open a pull request, file an issue, or post a comment on any platform.
