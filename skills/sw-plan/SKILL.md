---
name: sw-plan
description: "Writes the Spec of a non-Trivial Slicewright item in the repository, before any code - a full Spec with an approval stop on Standard, a Quick Spec on Fast, a bugfix Spec on a Bug - with decisions, a done-criteria table and tasks that are test first, one per behaviour. Also replans an approved plan that no longer serves. Use when the person says \"plan feature-43\", \"write the spec\", \"make the tasks\", \"replan feature-43\", \"the plan changed\", or when sw-develop finds no Spec folder."
metadata:
  kitVersion: "6.6.0"
  contractMajor: "6"
---

# Plan

## Before anything

1. Call `get_context`. Compare the major of its `contractVersion` with this kit's (6). If they differ, stop with one line: "This kit is for contract 6.x; the server speaks <its version>: install the kit tag of the server's major (`npx skills add dxaraujo/slicewright-skills@v<major>.x.y`)." Do nothing else.
2. Follow `rules` from `get_context`: they are what the team adopted from its lessons.
3. Speak to the person in their language (the profile language from `get_context`, or the project's).
4. Every call carries `origin: {agent, skill}`: your client's name and this skill's name. It is declared, never used to authorize.
5. Never write, print or ask for the token. It lives only in the environment variable `APP_MCP_TOKEN`.
6. `get_item` lists every transition from the item's status with its gates and a `nextAction` for each blocked one. Follow it; never hard-code the road of a status. A gate that is `pending` needs a person: stop and tell them.
   Approvals and state changes are always a person's, whatever the item's Autonomy: record one only after the explicit yes of the person operating; on an autopilot item with no one in the session, stop at the gate.
7. A write that fails (an MCP call or a file) is said to the person and stops the phase. Never go on as if it were recorded.
8. If what this skill needs from an earlier phase is missing (a Brief, a Spec, a plan, a branch), name the skill that produces it and stop.

The Brief is what and why, and lives in the app. The Spec is how, and lives in the repository on the item's branch. You write the Spec; the tasks you write drive `sw-develop`. The steps live in `tasks.md`, never in the app: the app has one Coding Task.

## Steps

Copy this list into your answer and tick it as you go.

- [ ] `get_item` and `get_brief`: track, type, size, Rules, Scenarios (`SC-01`), Constraints. Read the Brief again if a person may have changed it.
- [ ] Track: Trivial has no Spec, say so and stop. Larger than L: stop and offer to make it an Epic (the person decides).
- [ ] Format and folder (below).
- [ ] Hints from the person, then research.
- [ ] Decisions with alternatives.
- [ ] The Spec files of the track.
- [ ] Validation.
- [ ] Offer the plan review, then `record_task` and `log_progress`.
- [ ] Standard only: approval.

## The Spec in the repository

The Brief lives in the app; the Spec lives in the repository, on the item's branch. It traces to the Brief's Rules and Scenario codes and never repeats its status or approvals.

- **Format**: `openspec/` means OpenSpec; `.kiro/specs/` means Kiro. If both exist, ask the person which one this item uses, once. If neither exists, stop and name `sw-setup`, which asks once and creates the folder.
- **Folder**: named by the item, `feature-43` or `bug-234`: `openspec/changes/feature-43/` or `.kiro/specs/feature-43/`.
- **Files by track**:
  - Standard: Kiro `requirements.md`, `design.md`, `tasks.md`; OpenSpec `proposal.md`, `specs/<capability>/spec.md`, `design.md`, `tasks.md`.
  - Fast, a feature: the same in one pass, with no `design.md` review (Kiro) or the decisions closing `proposal.md` and no `design.md` (OpenSpec).
  - Bug: Kiro `bugfix.md`, `design.md`, `tasks.md`; OpenSpec `proposal.md`, a MODIFIED delta, `tasks.md`.
  - Trivial: no folder; everything is in the pull request.
  - A section with nothing to say reads "Not applicable."
- **Criteria**: Kiro, EARS numbered `N.M`, each ending with its Scenario code: `1.1 WHEN <trigger>, THEN the <system> SHALL <visible result> (SC-01)`. OpenSpec: `## ADDED`, `## MODIFIED` (the whole new text) or `## REMOVED Requirements`, each `### Requirement:` with a `#### Scenario: SC-01 <title>` using WHEN and THEN. Every Scenario of the Brief appears once, with its code and values.
- **`tasks.md`**: one task per behaviour, test first, with its done command and Scenario code; the last task is the full suite. Take the next unticked task and tick it in the commit that does it. Rework adds `[R1]`, `[R2]`.
- **Validation**: OpenSpec `openspec validate feature-43 --strict` before asking for approval and before the pull request; fix and run again, never skip.
- **Archive before merge**: when the full suite is green, the last commit is the archive (OpenSpec `openspec archive feature-43 --yes`; Kiro moves nothing). The agent never merges.

## Hints, then research

Ask the person once for hints: where to look, what to reuse, what to avoid. Their answer comes before the code, and a hint is checked, not trusted.

## Research before planning

Read the code before you write anything about it. Facts only: no plan, no opinion.

1. Write 3 to 7 questions you need answered before opening the code.
2. Then read, in this order: the structure of the area; the current flow; one or two analogues read end to end with their tests; what can be reused; the data; the tests; the documentation.
3. Every fact has `file:line`. What you looked for and did not find goes in a section "Not found".
4. A fact that has a source is found, never asked of the person.
5. Keep the notes to about 150 lines. They go to the Brief's References and to the progress log, not to a new file.
6. Stop when the questions are answered; do not read the whole repository.
7. Say where a fact is uncertain instead of filling the gap.

## Decisions

- Each real choice lists the alternatives (two or three), the one you recommend and the reason. A choice with no alternative is not a decision.
- An architectural or irreversible choice (a data model, a contract, a dependency, a migration): call the skill `sw-design` (agent `sw-architect`) for its alternatives and its recommendation; the choice is a stop: show it and wait for the person.
- If the repository already has an ADR folder (`docs/adr`, `docs/decisions`, `adr`), an architectural decision also gets an ADR there. If it does not, the decision stays in the Spec. Never create the folder.
- A rule, value or actor with no source in the Brief is a Question for the Brief, not a guess.

## What the Spec holds

- Criteria in the tool's format, every Scenario of the Brief once, with its code and its values. No criterion without a Rule or a Scenario.
- `design.md` in the tool's own format. Name the analogue, the files and the data the work touches (every path and table exists: check). Where the work writes data, say its idempotency, transaction boundary and concurrency. It always ends with the done-criteria table:

  | Scenario | How to run | Expected (the words of the Then) | Where to verify |
  |---|---|---|---|

  No graph of parallel waves.
- Standard writes the full Spec. Fast writes the Quick Spec in one pass: proposal, criteria and tasks, with the technical decisions closing the proposal on OpenSpec. A Bug writes `bugfix.md` (Current behaviour, Expected behaviour, Unchanged behaviour). Kiro on Standard goes one part at a time, asking "review now?" between them.
- Stay inside the Brief's scope and Constraints. The plan is short enough for one sitting.

## Tasks

- One task per behaviour, small and ordered, test first, each with its done command (read from the project's "Commands") and its Scenario code.
- A Bug's first task is the test that reproduces it.
- A preparatory refactor is its own task. The last task is the full suite.
- Every component in `design.md` appears in a task and every task traces to a component or a Scenario.

## Validate, then review and approve

- OpenSpec: `openspec validate <item> --strict`. Fix what it says and run again; never skip it. Kiro: check the plan against the rubric of `sw-review` (P1 to P8) yourself and say so.
- Offer the plan review: `sw-review`, plan rubric, before the approval. It runs apart from you; you never review your own plan.
- `record_task` (specification) with the Spec's location and `log_progress` with the resume point.
- Standard: show the Spec, read it first, and ask for approval. Fast and Bug: the plan ends here and `sw-develop` goes on, with no stop.

## Approvals are the person's

Never approve for a person. Show what is to be approved (read it first), ask in this session, and only after the person's yes call `record_approval` with their words in `personSaid` and the revision they saw. Never from an earlier session, never on your own judgment, never a gate you edited. A refused role or a `pending` result: stop and tell them.

## Replan mode

When the approved plan no longer serves (an architectural deviation, a review "back to plan", new approved text in the Brief):

- Read the Spec as it stands and the reason. Change only what changed.
- Add tasks; edit a task not yet started. Never untick a done task and never rewrite one that has a commit: the correction is a new task.
- Record why with `log_progress` `deviations`, `type: plan`, what changed and what it replaces.
- Validate again, offer the plan review, and on Standard ask the approval again: the old one does not cover the new plan.

## Red flags: stop

- A Scenario with no criterion, or a criterion with no Scenario.
- A task with no done command, or with a test after the code.
- A path, function or table cited without being opened.
- A choice taken for the person that was theirs.
- A done task unticked or rewritten in a replan.
- The plan approved by you.

## Never

Write code or tests; start `sw-develop` on Standard before the person approves; approve for a person; invent a rule, value or actor; create an ADR folder; untick a done task.
