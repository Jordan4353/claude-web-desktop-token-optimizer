# Context Compression

Use this reference when a conversation, document set, or multi-step task needs summarization or compaction.

## Safe compression workflow
1. Identify the purpose of the summary and the next task it must support.
2. Extract goals, constraints, permissions, decisions, exact values, evidence, status, unresolved issues, and next actions.
3. Remove repetition, conversational filler, and obsolete alternatives.
4. Preserve distinctions, negations, uncertainty, dates, units, identifiers, and dependencies.
5. Compare the compressed version against the source for omissions or changed meaning.
6. Keep or cite the original source when it remains available and may be needed for verification.

## Anchored iterative summarization
Prefer updating a stable summary over repeatedly regenerating it from scratch:
- Keep the existing verified summary as the anchor.
- Add only new material facts and decisions.
- Correct or mark superseded items explicitly.
- Periodically reconcile the summary against the source context.
This reduces drift, but the anchor must not become unquestionable: verify it when conflicts or high-impact changes appear.

## Recommended checkpoint structure
Use only sections that are relevant:
- **Goal**
- **Decisions**
- **Constraints and permissions**
- **Status**
- **Key facts and exact values**
- **Sources and artifacts**
- **Open issues**
- **Next action**

Keep checkpoints portable and self-contained. Replace vague phrases such as "the previous file" with a precise filename, stable reference, or source location when available.

## What must not be lost
- User instructions, scope limits, and tool/source permissions
- Exact numbers, units, dates, paths, names, versions, and error messages
- Decisions and the reasons that materially affect them
- Safety warnings, uncertainty, conflicting evidence, and assumptions
- Completed versus pending work
- Dependencies and next actions

## Compression methods to avoid by default
- Opaque encodings that a future model cannot reliably interpret
- Aggressive lossy summaries of legal, medical, financial, safety, or technical details
- Replacing source evidence with unsupported conclusions
- Repeated full rewrites that progressively erase nuance

## Cost test
A shorter summary is not a win if it causes retrieval, re-analysis, mistakes, or repeated work. Evaluate total tokens and successful task completion, not summary length alone.
