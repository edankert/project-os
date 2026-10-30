# Project: project-os (documentation framework template)

The session-start hook prints the current focus and in-flight work from SNAPSHOT.yaml.
Read CONTEXT.md for the full project-os contract, edit policy, and invariants.

## Role of this repo

This is the canonical project-os template. Changes to files under tools/instructions/
and tools/skills/ propagate to all downstream repos via the sync mechanism
(see tools/instructions/SYNCING.md).

When editing instruction or skill files:
- Ensure changes are broadly applicable (not project-specific)
- Update any templates or Bases views that rely on changed rules
- Consider impact on all 6 downstream repos

## project-os documentation system (core rules -- always active)

@tools/instructions/LIFECYCLE.md

## Reference instructions (read when relevant)

These files contain detailed rules. Read them when performing the related operation:
- Status taxonomies and transitions: tools/instructions/STATUSES.md
- Quality, close-out, and verification gating: tools/instructions/QUALITY.md
- Snapshot structure and update rules: tools/instructions/SNAPSHOT.md
- Allowed taxonomy values: tools/instructions/TAXONOMY.md
- Required link graphs: tools/instructions/TRACEABILITY.md
- ADR conventions: tools/instructions/DECISIONS.md
- Ownership rules: tools/instructions/OWNERSHIP.md
- Obsidian conventions: tools/instructions/OBSIDIAN.md
- Writing clearly (prose, commit messages, replies): tools/instructions/WRITING.md
- Markdown authoring: tools/instructions/MARKDOWN.md
- Handoff/recovery: tools/instructions/HANDOFF.md
- Importing from existing projects: tools/instructions/IMPORTING.md
- Acceptance test sections and lifecycle: tools/instructions/TESTING.md
- Test runs and CI results you can watch: tools/instructions/TEST-RUNS.md
- Hook contracts: tools/instructions/HOOKS.md
- Syncing template updates: tools/instructions/SYNCING.md

## Skill playbooks (read before performing these operations)

- Issue intake: tools/skills/issue-intake/SKILL.md
- Phase planning: tools/skills/phase-planning/SKILL.md
- Feature scaffold: tools/skills/feature-scaffold/SKILL.md
- Task breakdown: tools/skills/task-breakdown/SKILL.md
- Close-out: tools/skills/close-out/SKILL.md
- Change note: tools/skills/change-note/SKILL.md
- Status transition: tools/skills/status-transition/SKILL.md
- Snapshot sync: tools/skills/snapshot-sync/SKILL.md
- Test authoring: tools/skills/test-authoring/SKILL.md
- ADR authoring: tools/skills/adr-authoring/SKILL.md
- Risk scan: tools/skills/risk-scan/SKILL.md
- Independent review: tools/skills/independent-review/SKILL.md
- Docs audit: tools/skills/docs-audit/SKILL.md
- Ad-hoc intake: tools/skills/ad-hoc-intake/SKILL.md
- Inbox triage: tools/skills/inbox-triage/SKILL.md
- Workflow authoring: tools/skills/workflow-authoring/SKILL.md
- Backlog grooming: tools/skills/backlog-grooming/SKILL.md
- Risk mitigation: tools/skills/risk-mitigation-planning/SKILL.md
- Impact analysis: tools/skills/impact-analysis/SKILL.md
- Release preparation: tools/skills/release-prep/SKILL.md
- Release verification: tools/skills/release-verification/SKILL.md
- Release test procedure: tools/skills/release-test-procedure/SKILL.md
- Release test preparation: tools/skills/release-test-prep/SKILL.md
- Adapter sync: tools/skills/adapter-sync/SKILL.md
- Project init: tools/skills/project-init/SKILL.md
- Project derive: tools/skills/project-derive/SKILL.md
- Design authoring: tools/skills/design-authoring/SKILL.md

## A goal ends when the agent's work is handed over

A Claude Code `/goal` has a separate checker that reads the goal's condition after every turn and keeps the session going until the condition holds. If the condition needs a step only the person can do, such as a manual walk, an acceptance or a decision, the checker can never pass. On 2026-10-30 a project-os-cockpit goal, "implement and test phase-0018 fully", counted Edwin's manual walks as part of "test" and looped for hours after the agent's work was done. During that loop, the cockpit's bar filled with repeat question cards, and Edwin answered the same decision eight times.

- **Word a goal so an agent can meet it.** Name what an agent can finish and check, and end at the hand-over. For example: "PHASE-047's tasks are done, the automated suites pass, and the manual checks are handed to Edwin."
- **Check the goal when it is set.** If its condition includes a step only the person can do, say so before starting work, and suggest wording like the example above.
- **When a goal is stuck on the person, stop and say so once.** List what is left, one decision per item, and tell the person that `/goal clear` ends the goal. A bare `/goal` does not end it. Answer each later check with one line.
- **Before listing what waits on the person, check what they already answered**: the cockpit bar (`.cockpit/cards.json`) and the notes.

## Project-specific notes

This repo contains the template itself. Documentation under docs/ tracks
the development of the project-os framework. Template files under
docs/__templates__/ and docs/__bases__/ are synced to downstream repos.
