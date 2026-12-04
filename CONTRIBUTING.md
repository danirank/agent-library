# Contributing an agent

Open a pull request from a branch that adds one agent as `agents/<role>.md`. Never push to `main`.

## Acceptance criteria

An agent is accepted only if it is:

1. **Generic** – no project, customer, person or domain-specific details (names, paths, sources, examples).
2. **Template-conformant** – follows the agent template from agent-team (`skills/documentation-standards/templates/agent.md`): valid frontmatter and the sections Purpose · Inputs · Steps · Output · Return to manager · Rules.
3. **Minimal in tools** – `tools` lists only what the role needs, and the PR explains each one.
4. **Clear about when to use it** – the `description` says when the team manager should delegate to it.
5. **Proven** – used successfully in at least one project (name the source project in the PR).

Also: kebab-case file and `name`, unique among existing agents, written in English.

## Review

A reviewer checks the criteria above using the PR template checklist. After merging, bump `version` in `.claude-plugin/plugin.json`.
