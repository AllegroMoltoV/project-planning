# Implementation Planning with Independent Review

[![a11v lab](https://a11v.dev/badge.svg)](https://a11v.dev/project-planning)

Turn a change request into a plan that another session can pick up. The plan records dependencies, acceptance checks, review findings and the decision still needed before implementation.

## Try it

Copy [the skill folder](skills/project-planning/) into your agent's skills directory, keeping the folder name and its contents together. For a project install, use `.agents/skills/project-planning/` in Codex or `.claude/skills/project-planning/` in Claude Code. Start a fresh session.

> Plan a CSV export for the filtered orders view. The existing download ignores filters. Preserve existing access checks. No changes yet.

Expect a decision about export scope, a way to test it with restricted accounts, and a plan awaiting approval. A review of an existing proposal alone covers only one step of this workflow.

See the [worked example](skills/project-planning/references/example.md).

## Access

Use existing decision IDs when available. A standalone plan can hold the decision table if there is no shared record.

Works in chat with the supplied requirements. Repository inspection, saving a plan and delegating a read-only review depend on the permissions you grant. Without a separate reviewer, the plan identifies the self-review and leaves independent review open. Planning grants no permission to implement. No scripts, credentials or companion skills required.

[MIT license](LICENSE)

---

<img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-light.svg#gh-light-mode-only" alt="a11v lab" width="120"><img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-dark.svg#gh-dark-mode-only" alt="a11v lab" width="120">

by [a11v lab](https://a11v.dev/project-planning).

a11v lab のロゴは、このリポジトリのライセンスの対象外です。 / The a11v lab logo is not covered by this repository's license.
