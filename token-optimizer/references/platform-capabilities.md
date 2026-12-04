# Platform and Runtime Capabilities

Use this reference when an optimization depends on features of the desktop assistant, model host, runtime, or orchestration layer.

## Capability verification
Before relying on a capability, verify that the current host explicitly exposes and supports it. Examples include:
- Token/context usage telemetry
- Context-window configuration
- Prompt caching or KV-cache controls
- Tool-output masking or truncation
- Filesystem access and persistent artifacts
- Automatic checkpointing or memory
- MCP permissions and approval controls
- Parallel agents or delegated tasks

Do not infer support from another product, model, version, or deployment.

## Limits of a Skill
A Skill generally provides instructions to the model. By itself it cannot:
- Change the model's context window or tokenizer
- Prevent the host from transmitting conversation history, system prompts, or tool definitions
- Guarantee prompt caching or manipulate hidden KV caches
- Enforce permissions outside the host's permission system
- Measure exact token counts without telemetry or a tokenizer
- Persist memory, create files, or trigger background work without supported tools
- Guarantee identical behavior across different models and desktop assistants

## Conditional techniques
- **Prefix stability / cache awareness:** use only when the host documents cache semantics.
- **Observation masking:** use only when the runtime supports hiding or selectively retaining tool observations.
- **Compaction:** use only when the host or workflow supports safe context replacement; preserve a recoverable checkpoint.
- **Context partitioning:** use when retrieval is supported and navigation overhead is lower than the context saved.
- **Automatic checkpoints:** use only when a real trigger and persistence mechanism exist.

## User-facing claims
Distinguish clearly between:
- A behavior the Skill can recommend
- A capability the host supports
- An action that was actually executed and confirmed

Never describe a recommendation as an automatic platform feature.
