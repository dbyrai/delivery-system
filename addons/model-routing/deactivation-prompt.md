# Remove model routing overrides

```text
Read the setup summary below. Confirm the target client with me if unclear.
Undo only recorded model-routing changes for that client in this project.

- Codex uses top-level model and model_reasoning_effort in .codex/agents/*.toml.
- Claude Code uses model and effort in YAML frontmatter in .claude/agents/*.md.

Restore a field only if its current state matches the recorded setup result,
including absence. Remove fields originally absent and restore fields removed
during setup. Preserve subsequent edits, Markdown bodies and all other fields.
Skip and report conflicts, missing files and incomplete records. Validate the
selected client's TOML or YAML frontmatter and review the diff.

Paste the change summary from setup here:
```
