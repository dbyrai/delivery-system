# Review model assignments when the catalog changes

Copy the prompt below into a project session. Replace Codex with Claude Code
if needed. Attach the previous review summary for the same client if available.

```text
Review my existing subagent model assignments. Target client: Codex.

1. Read the project rules, role descriptions and existing profiles for the
selected client. For Codex, inspect model and model_reasoning_effort in
.codex/agents/*.toml. For Claude Code, inspect model and effort in the YAML
frontmatter of .claude/agents/*.md. Show configured client defaults separately.
Distinguish pinned IDs, aliases, inheritance and absent fields. Flag unknown
runtime values.

2. Check the client's available model IDs and supported effort levels.
Record the date and source. If necessary, ask for the model picker or catalog.
Compare against my previous snapshot. On the first run, list unused models
without assuming they are new. Verify the status of missing IDs before
declaring them retired.

3. Evaluate each role using its tasks, existing preferences, model descriptions
and test results. Keep working assignments unless there is a specific reason
to change them. Avoid inferring performance or cost from model names alone.

4. Show one row per role with current and proposed model IDs, current and
proposed effort, binding before and after, rationale and a decision (keep,
switch or test). Flag compatibility issues and identify any changes to pins.

5. Where evidence is missing, propose a representative comparison task for
each candidate. Use the same input for both models and define measurable
criteria such as passing tests, missed defects and elapsed time. Ask which
comparisons to run and wait for my answer.

6. Show the planned diff and wait for explicit approval before editing files.
Obtain explicit approval for each pin replacement. Apply only approved model
and effort changes to existing profiles for this client. Preserve permissions,
role instructions and unrelated settings. Validate TOML or YAML frontmatter
and review the resulting diff. Without write access, provide a patch.

Return a dated summary with the client, catalog, supported effort levels,
role assignments and test results. For each edit, record the path, field,
original value and applied value, marking absent fields explicitly. Identify
unverified settings. Ask me to save the summary for rollback and future reviews.
```
