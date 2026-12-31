# Model routing for subagents

Copy the [setup prompt](integration-prompt.md) into Codex, Claude, or ChatGPT.
This example is inactive by default. It targets Codex agent files. If the
assistant lacks project access, paste the relevant files into the chat.

The assistant asks for your current Codex settings as needed and suggests a
model and reasoning effort for each role and active skill. For example, you
could reply with the following instructions.

> Accept all suggestions with two exceptions. For content-editor, inherit the
> model and set reasoning effort to low. For tdd, pin the currently selected
> model and use high reasoning effort.

Skills such as `tdd` and `diagnosing-bugs` share the settings of the backend
subagent that runs them. If your preferences conflict, the assistant asks
you to choose one configuration for that role.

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

Without overrides, Codex applies its subagent defaults, typically the main
agent’s settings. Check which reasoning levels your model supports.
[Codex documentation](https://developers.openai.com/codex/subagents/)

Save the original values reported during setup. You will need them to
[remove the overrides](deactivation-prompt.md).
