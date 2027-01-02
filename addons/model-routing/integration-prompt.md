# Set up model routing with Codex, Claude, or ChatGPT

```text
Guide me through choosing models for project subagents. Wait for my answer
after each question. Edit files only after I have made my choices.

1. Ask which client to configure (Codex or Claude Code) and wait for my
answer. Configure one client per run regardless of which assistant guides me.
Read the project rules, shared role guidance in .github/agents/, and existing
agent files for the selected client only. For Codex, read .codex/agents/*.toml
and addons/model-routing/roles.toml as an example. For Claude Code, read
.claude/agents/*.md and use the example table in addons/model-routing/README.md.
Use existing client files as the role inventory. Skip missing example roles
and report them once. Include only verified active project skills and skills
I explicitly request. Ignore illustrative skill names. If none are confirmed,
continue directly to model selection without asking for a skill list. If you lack
project access, ask for the relevant file excerpts and skill names.

2. Check the current model and reasoning effort in the selected client
and identify the available models and effort levels. Distinguish the target
client's active selection from its configured defaults and your own chat model.
Never guess model IDs. If the active selection is unknown, show any verified
defaults and offer a choice: use those defaults for recommendations, inherit
both settings, or provide the selection as text or a screenshot. Ask only
for missing information. When defaults are available, offer this sample reply:

“Use the configured defaults as the baseline. Recommend a model and reasoning
effort for each existing role. Skip missing roles and skills for this run.
Wait for my approval before editing any files.”

Use the actual project role count and verified default values when presenting
the example. Choosing a baseline alone does not authorize file edits.

3. Build a role-specific model routing plan. Use the baseline for comparison.
Read model descriptions from the selected client's catalog when available.
Map routine edits to a lightweight candidate, planning and implementation
to a general-purpose candidate, and architecture, regression analysis and
high-risk operations to a deep-review candidate. Adjust for actual tasks.

If the catalog lists only IDs and effort levels, propose a trial mapping
using distinct compatible IDs from my list. Label it experimental. Explain
the task each candidate will be tested on. Never infer speed, cost or quality
from model names. For a mixed workload with multiple compatible models,
propose at least two distinct pinned IDs unless I requested inheritance.
If only one model is available, explain the constraint. If IDs are unknown,
ask for the model list before proposing assignments.

Show one row per existing role and included skill with task, responsible role,
current settings, proposed exact model ID, binding, supported effort and rationale.
Use explicit model pins by default. Offer inheritance as an opt-in alternative.
Respect my existing choices and delegation rules. Flag unsupported combinations.

4. Summarize the exact model and effort changes by file. Provide a copyable
approval reply using the actual proposed IDs, roles and effort values. Group
roles with identical settings. Wait for approval before writing. Accept
“accept all suggestions” or individual overrides such as “content-editor:
inherit both”. Apply approved pins even when the ID matches today's default.
Distinguish fixed IDs, dynamic inheritance, and keeping existing settings.
Explain that skills running in one agent share its settings. If two skills
in one role need different settings, ask me to choose shared settings or
leave the role unchanged. List unresolved skill requests. When preferences
conflict, show the revised mapping and wait for my decision.

Apply my choices only to existing project files for the selected client.
Keep unchanged fields intact. Check model and effort support for the installed
client version. Leave unsupported or uncertain choices pending and report them.

- Codex: edit only top-level model and model_reasoning_effort in the matching
  .codex/agents/*.toml files. Remove the corresponding key for inheritance.
  Omit template section headings.
- Claude Code: edit only model and effort in the YAML frontmatter of the
  matching .claude/agents/*.md files. Use model: inherit for explicit parent
  inheritance. Use an available alias or exact ID as requested. Remove effort
  for the client default. Preserve the Markdown body and frontmatter delimiters.

Preserve all other settings and shared role files. Report missing roles.
Without write access, provide a diff or client-specific field snippets.
Validate TOML for Codex or YAML frontmatter for Claude Code. Review the diff
for changes to permissions, sandbox settings, role references, and unrelated
content. Report the client, file path, field, original value and applied value
for each change. Distinguish absent fields from unknown values. Flag any
unverified runtime settings. Ask me to save this summary for removal.
```
