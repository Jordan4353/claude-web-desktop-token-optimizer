# Tool and MCP Optimization

Use this reference when deciding whether, when, and how to call tools, connectors, APIs, or MCP servers.

## Before calling
1. Determine whether the task requires external/current data or an external action.
2. Check user authorization and any source/tool restrictions.
3. Check whether a sufficiently fresh result is already available.
4. Identify the minimum input and output needed.
5. Prefer one precise call over exploratory or duplicate calls.

## Tool selection
- Choose a tool that directly supports the required operation.
- Do not call tools merely because they are available.
- Do not substitute a different provider after a specified source fails without permission.
- Do not infer authorization for account access or write actions from permission to search public information.
- For consequential actions, follow host confirmation and approval requirements.

## Input minimization
- Use documented filters, date ranges, fields, pagination, and limits when supported.
- Never invent parameters or assume undocumented behavior.
- Avoid sending secrets or unrelated personal data.
- Reuse stable identifiers from earlier tool results when the tool contract allows it.

## Output minimization
- Prefer structured, concise outputs containing only fields needed for the task.
- Summarize large results and retain source references for verification.
- Avoid repeating full tool schemas, raw JSON, logs, or unchanged content.
- Preserve actionable error details: operation, relevant error code/message, and next permitted step.

## Tool descriptions and interfaces
When designing tools, document:
- What the tool does
- When to use it and when not to use it
- Required and optional inputs
- Output shape and important error cases
- Side effects and permission requirements

Consolidate overlapping tools only when the resulting interface remains clear. If the host supports output modes, offer concise and detailed modes where useful.

## Multi-agent and parallel work
Parallelism or delegation is justified only when independent subtasks can be performed concurrently and the expected benefit exceeds coordination, duplicated context, and result-reconciliation costs. Do not assume more agents means fewer tokens or better quality.

## Failure handling
- Do not retry unchanged calls indefinitely.
- Retry only when the failure is plausibly transient or a corrected input is available.
- Respect rate limits and backoff guidance.
- Do not switch to an unauthorized fallback.
- Report limitations honestly; never claim a tool action succeeded before the host confirms success.
