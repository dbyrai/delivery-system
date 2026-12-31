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
Identify active skills from the project
integrations and ask which additional skills I want to include. If you lack
project access, ask for the relevant file excerpts and skill names.

2. Check the current model and reasoning effort in the selected client
and identify the available models and effort levels. If you cannot see them,
ask for the current selection and available options as text or a screenshot.
Distinguish your own chat model from the model selected in the target client. Never guess
model IDs. Offer inheritance when the current selection is unknown.

3. Show one row per role and one per individual skill. Include the task,
responsible role, current settings, proposed model, reasoning effort, and a
brief rationale. Start with the currently selected model. Consider existing
overrides, example values, complexity, and risk. When the available models'
capabilities are known, suggest a fast model for content edits and a highly
capable model for architecture or security reviews. Flag compatibility
questions and follow the project's delegation rules.

4. Ask which model and reasoning effort I want for each row. Accept a single
answer such as “accept all suggestions” or individual choices such as
“tdd: pin the current model, high” and “content-editor: inherit both”.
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
