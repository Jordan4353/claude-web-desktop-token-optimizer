# Context Optimization

Use this reference when selecting, ordering, or reducing information supplied to a model.

## Context is more than chat history
A task context may include system/developer instructions, conversation turns, tool schemas, retrieved documents, tool outputs, files, intermediate reasoning artifacts, and user-provided constraints. The host controls which of these are transmitted; this Skill can only guide how available context is used.

## Selection principles
- **Relevance before volume:** retain information that changes the answer, action, safety assessment, or verification.
- **Sufficiency before exhaustiveness:** retrieve enough evidence to answer reliably, not every available record.
- **Preserve constraints:** never discard explicit user requirements, permissions, exclusions, exact values, deadlines, or acceptance criteria.
- **Preserve provenance:** keep source identity, timestamp/version, scope, and uncertainty for material evidence.
- **Avoid duplication:** refer to a stable, accessible source or artifact instead of repeating a large body of content.

## Placement and ordering
- Put the task goal, hard constraints, and critical decisions where they are easy to retrieve.
- Keep related facts together and distinguish current decisions from superseded history.
- For long contexts, use clear headings, labels, and compact structured summaries.
- Do not assume a universal "middle is forgotten" threshold. If the host/model has known placement guidance, follow it; otherwise use clear organization and repeat only critical constraints when justified.

## Context partitioning
Separate information by purpose when doing so improves retrieval or reduces interference:
- Instructions and permissions
- Current task state and decisions
- Evidence and source excerpts
- Open questions and next actions
- Historical/background material

Partitioning is not automatically beneficial. Avoid creating many tiny fragments that increase navigation overhead.

## Cache and prefix considerations
If a host documents prompt-prefix or KV-cache behavior, keep stable prefixes unchanged where practical and place variable task data later. Do not claim cache savings or manipulate hidden cache behavior without explicit host support.

## Decision rule
Remove a context item only if it is irrelevant, duplicated, superseded, recoverable from an accessible source, or safely summarized without losing a material distinction. When uncertain about a consequential detail, preserve it or retrieve it again.
