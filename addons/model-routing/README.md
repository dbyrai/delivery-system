# Model routing for subagents

Copy the [setup prompt](integration-prompt.md) into Codex, Claude, or ChatGPT.
Choose Codex or Claude Code as the target client, regardless of which assistant
guides you. Run setup separately for each client and save each change summary.
The example is inactive until you apply your choices. If the assistant lacks
project access, paste the relevant files into the chat.

The assistant suggests a model and effort level for each role and active skill.
For example, you could reply as follows.

> Accept all suggestions with two exceptions. For content-editor, inherit the
> model and set reasoning effort to low. For tdd, pin the currently selected
> model and use high reasoning effort.

When two skills such as `tdd` and `diagnosing-bugs` share a backend agent,
choose one configuration for that role. The prompts edit agent settings only.

## Example role assignments

| Role | Example task | Model | Reasoning effort |
| --- | --- | --- | --- |
| project-manager | Plan dependencies | Inherited | medium |
| content-editor | Update metadata | Fast | low |
| backend-developer | Implement an API | Inherited | medium |
| frontend-developer | Build a form | Inherited | medium |
| qa-engineer | Isolate a regression | Inherited | high |
| devops-engineer | Plan a migration | High-capability | high |
| technical-lead | Review an architecture decision | High-capability | high |
| security-reviewer | Perform an explicitly requested security review | High-capability | high |

“Fast” and “High-capability” describe the models you can choose.
## Client settings

Paths are relative to the project root. Keep shared role instructions in
`.github/agents/` and preserve references to them in each client file.

### Claude Code

In `.claude/agents/<role>.md`, edit the YAML frontmatter between the opening
and closing `---` lines. For example, add these fields alongside the existing
`name` and `description` when the client supports them.

```yaml
model: inherit
effort: medium
```

Use `inherit` for the parent model or choose an available alias or model ID.
Omit `effort` for the client default. Check support for the selected model
and installed version. [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)

### Codex

The [TOML template](roles.toml) sets only reasoning effort. Each section
names a file under `.codex/agents/`. Copy only the fields below the section
heading into the corresponding file before `developer_instructions`.
To pin a model, add `model = "<model-id>"` there using the actual model ID.

## When does the model change?

The main agent can handle a small API fix itself using its current model.
When it delegates a larger API implementation to `backend-developer`, that
subagent uses its own settings. A separate architecture review by
`technical-lead` can use another model. Selecting a role alone does not
start a subagent.

In Codex, without overrides, the client applies its subagent defaults, typically the main
agent’s settings. Check which reasoning levels your model supports.
[Codex documentation](https://developers.openai.com/codex/subagents/)

Save the original values reported during setup. You will need them to
[remove the overrides](deactivation-prompt.md).
