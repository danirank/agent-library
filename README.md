# agent-library

A Claude Code plugin with shared, reviewed agents for reuse across projects. Agents appear in Claude Code as `agent-library:<name>`. The team manager in the [agent-team](https://github.com/danirank/agent-team) plugin searches this library first when it proposes a team.

## How agents get here

Only through reviewed pull requests:
- from the agent-team manager's **Promote** phase, which generalizes a project agent and opens a PR from a branch; or
- from colleagues, following the same rules.

Every agent must meet the criteria in [CONTRIBUTING.md](CONTRIBUTING.md). Nobody pushes directly to `main`.

> **Protect `main`:** enable branch protection (or a ruleset) on `main` that requires a pull request with at least one approving review and blocks direct and force pushes, so changes only arrive via PR. <!-- TODO: enable on GitHub -->

## Install

Via the marketplace in the agent-team repo (private repos: use the full HTTPS URL so git uses your existing credentials):

```
/plugin marketplace add https://github.com/danirank/agent-team.git
/plugin install agent-library@agent-team-plugins
```

## Update

After a PR is merged, bump `version` in `.claude-plugin/plugin.json` (installed copies only update when the version changes). Users then run:

```
/plugin marketplace update agent-team-plugins
claude plugin update agent-library@agent-team-plugins
```

or update from `/plugin` (Installed tab), and `/reload-plugins` in a running session.

## Layout

```
.claude-plugin/plugin.json          plugin manifest
agents/<role>.md                    one file per agent
CONTRIBUTING.md                     acceptance criteria
.github/pull_request_template.md    PR checklist
```
