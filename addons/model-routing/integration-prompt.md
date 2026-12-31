# Set up model routing with Codex, Claude, or ChatGPT

```text
Guide me through choosing models for Codex subagents. Wait for my answer
after each question. Edit files only after I have made my choices.

1. Read the project rules, .codex/agents/*.toml, and the example settings in
addons/model-routing/roles.toml. Identify active skills from the project
integrations and ask which additional skills I want to include. If you lack
project access, ask for the relevant file excerpts and skill names.

2. Check the current model and reasoning effort in the target Codex client
and identify the available models and effort levels. If you cannot see them,
ask for the current selection and available options as text or a screenshot.
Distinguish your own chat model from the model selected in Codex. Never guess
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
Explain that each skill uses the model of the agent running it. If two skills
in one role need different settings, ask me to choose shared settings or
leave the role unchanged. List unresolved skill requests. When preferences
conflict, show the revised mapping and wait for my decision.

Update only the top-level model and model_reasoning_effort fields in the
corresponding existing files according to my choices. Remove the relevant
local field for inheritance. Omit template section headings. Preserve local
customizations and report missing roles. If you lack write access, provide
an applicable diff for the supplied files or the relevant TOML fields.

Validate TOML syntax and review the diff, including sandbox_mode and role
references. Report the old and new values for each changed field, mark
previously absent fields, and identify any unverified runtime settings.
```
