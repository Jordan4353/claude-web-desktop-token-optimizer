# token-optimizer

A portable Agent Skill for reducing unnecessary token use, context growth, retrieval, and tool calls without sacrificing correctness, safety, permissions, or completion.

## Package layout

- `SKILL.md`: concise entry point and routing rules.
- `references/`: focused guidance loaded only when relevant.
- `tests/test-cases.yaml`: behavioral regression scenarios for execution in a compatible host.

## Installation

Install the `token-optimizer` directory using the Skill installation/import mechanism supported by your assistant. The exact location and activation procedure vary by host. This package does not assume Claude Code or any single vendor runtime.

## Validation status

The package includes static validation performed during generation (front matter, required files, internal reference links, YAML parsing, and basic rule consistency checks). The YAML scenarios are test specifications, not evidence that a model passed behavioral tests. Behavioral tests must be run in each target host/model environment.

## License and provenance

Original wording written for this package. Concepts are general context-engineering practices; no third-party repository files are bundled or copied. Review the applicable host's Agent Skills specification before deployment.
