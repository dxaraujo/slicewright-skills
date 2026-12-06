---
name: sw-plan
description: "Writes the Spec of a Slicewright Feature or Bug in the repository while it is Accepted, before any code - a full Spec for a feature, a bugfix Spec for a bug - commits it on the item's branch, declares it as the plan and asks the one approval of the Brief and the plan, with decisions, a done-criteria table and tasks that are test first, one per behaviour. Also replans a plan that no longer serves. Use when the person says \"plan feature-43\", \"write the spec\", \"make the tasks\", \"replan feature-43\", \"the plan changed\", or an item in Accepted has its Brief and no plan yet."
metadata:
  kitVersion: "9.3.0"
  contractMajor: "9"
---

# Plan

## Before anything

1. Call `get_context`. Compare the major of its `contractVersion` with this kit's (9). If they differ, stop with one line: "This kit is for contract 9.x; the server speaks <its version>: install the kit tag of the server's major (`npx skills add dxaraujo/slicewright-skills@v<major>.x.y`)." Do nothing else.
2. Follow `rules` from `get_context`: they are what the team adopted from its lessons.
3. Speak to the person in their language (the profile language from `get_context`, or the project's).
4. Every call carries `origin: {agent, skill}`: your client's name and this skill's name. It is declared, never used to authorize.
5. Never write, print or ask for the token. It lives only in the environment variable `APP_MCP_TOKEN`.
6. `get_item` lists every transition from the item's status with its gates and a `nextAction` for each blocked one. Follow it; never hard-code the road of a status. A gate that is `pending` needs a person: stop and tell them.
   Approvals and state changes are always a person's, whatever the item's Autonomy: record one only after the explicit yes of the person operating; on an autopilot item with no one in the session, stop at the gate.
7. A write that fails (an MCP call or a file) is said to the person and stops the phase. Never go on as if it were recorded.
8. If what this skill needs from an earlier phase is missing (a Brief, a Spec, a plan, a branch), name the skill that produces it and stop.

The Brief is what and why, and lives in the app. The Spec is how, and lives in the repository on the item's branch. You write the Spec, commit it, and declare it to the app as the plan; the person then approves the Brief and the plan together. The tasks you write drive `sw-develop`. The steps live in `tasks.md`, never in the app: the app has one Coding Task.

## Steps

Copy this list into your answer and tick it as you go.

- [ ] `get_item` (with `include` `links`: its reference links) and `get_brief`: type, size, Rules, Scenarios (`S-01`), Constraints. Read the Brief again if a person may have changed it.
- [ ] Type: a feature or a bug in Accepted, after `sw-refine`. A task has no Spec (everything is in the pull request): say so and stop. Larger than L: stop and offer to make it an Epic (the person decides).
- [ ] Format and folder (below).
- [ ] Hints from the person, then research.
- [ ] Decisions with alternatives.
- [ ] The Spec files of the type.
- [ ] Validation.
- [ ] Commit the Spec on the item's branch and declare the plan.
- [ ] Offer the plan review, then `record_task` and `log_progress`.
- [ ] The one approval of the Brief and the plan.

## The Spec in the repository

The Brief lives in the app; the Spec lives in the repository, on the item's branch. It traces to the Brief's Rules and Scenario codes and never repeats its status or approvals.

- **Format**: `openspec/` means OpenSpec; `.kiro/specs/` means Kiro. If both exist, ask the person which one this item uses, once. If neither exists, stop and name `sw-setup`, which asks once and creates the folder.
- **Folder**: named by the item, `feature-43` or `bug-234`: `openspec/changes/feature-43/` or `.kiro/specs/feature-43/`.
- **Files by type**: the type of the item decides them.
  - Feature: Kiro `requirements.md`, `design.md`, `tasks.md`; OpenSpec `proposal.md`, `specs/<capability>/spec.md`, `design.md`, `tasks.md`.
  - Bug: Kiro `bugfix.md`, `design.md`, `tasks.md`; OpenSpec `proposal.md`, a MODIFIED delta, `tasks.md`.
  - Task: no folder; everything is in the pull request.
  - An Epic and a Request have no Spec.
  - A section with nothing to say reads "Not applicable."
- **Criteria**: Kiro, EARS numbered `N.M`, each ending with its Scenario code: `1.1 WHEN <trigger>, THEN the <system> SHALL <visible result> (S-01)`. OpenSpec: `## ADDED`, `## MODIFIED` (the whole new text) or `## REMOVED Requirements`, each `### Requirement:` with a `#### Scenario: S-01 <title>` using WHEN and THEN. Every Scenario of the Brief appears once, with its code and values.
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
5. Keep the notes to about 150 lines, in the progress log (`log_progress` resume), not in a new file. List each source with a title and a URL or a path in the repository: the skill records it as a reference link of the item (`update_item_state` `reference`). The findings go where they are used: Questions and Rules in refinement, the pitch of an Epic, `design.md` at plan time.
6. Stop when the questions are answered; do not read the whole repository.
7. Say where a fact is uncertain instead of filling the gap.

## Decisions

- Each real choice lists the alternatives (two or three), the one you recommend and the reason, and is written into `design.md`. A choice with no alternative is not a decision. The plan never writes a Decision into the Brief.
- An architectural or irreversible choice (a data model, a contract, a dependency, a migration): call the skill `sw-design` (agent `sw-architect`) for its alternatives and its recommendation; the choice is a stop: show it and wait for the person.
- If the repository already has an ADR folder (`docs/adr`, `docs/decisions`, `adr`), an architectural decision also gets an ADR there. If it does not, the decision stays in the Spec. Never create the folder.
- A rule, value or actor with no source in the Brief is a Question for the Brief, not a guess.

## What the Spec holds

- Criteria in the tool's format, every Scenario of the Brief once, with its code and its values. No criterion without a Rule or a Scenario.
- `design.md` in the tool's own format. Name the analogue, the files and the data the work touches (every path and table exists: check). Where the work writes data, say its idempotency, transaction boundary and concurrency. It always ends with the done-criteria table:

  | Scenario | How to run | Expected (the words of the Then) | Where to verify |
  |---|---|---|---|

  No graph of parallel waves.
- A feature writes the full Spec; a bug writes the bugfix Spec (Kiro `bugfix.md`: Current behaviour, Expected behaviour, Unchanged behaviour; OpenSpec: `proposal.md`, a MODIFIED delta, `tasks.md`). Kiro goes one part at a time, asking "review now?" between them.
- Stay inside the Brief's scope and Constraints. The plan is short enough for one sitting.

## Tasks

- One task per behaviour, small and ordered, test first, each with its done command (read from the project's "Commands") and its Scenario code.
- A Bug's first task is the test that reproduces it.
- A preparatory refactor is its own task. The last task is the full suite.
- Every component in `design.md` appears in a task and every task traces to a component or a Scenario.

## Validate, declare, review and approve

- OpenSpec: `openspec validate <item> --strict`. Fix what it says and run again; never skip it. Kiro: check the plan against the rubric of `sw-review` (P1 to P8) yourself and say so.
- Commit the Spec on the item's branch. Declare it: `log_progress` `plan` with `digest` the git tree hash of the Spec folder (`git rev-parse HEAD:openspec/changes/feature-43`) and `path` the folder. The server raises the plan revision only when the digest differs, so declaring the same Spec again changes nothing.
- Offer the plan review: `sw-review`, plan rubric, before the approval. It runs apart from you; you never review your own plan. Its verdict stays in the session: the app records no plan review.
- `record_task` (specification) with the Spec's location and `log_progress` with the resume point.
- Then ask the one approval of the Brief and the plan (below). After it is recorded, and when `get_item` says its gates pass, `refine_to_ready` with `complete_transition` takes the item to Ready. `sw-develop` starts only from Ready.

## Approvals are the person's

Never approve for a person. Show what is to be approved (read it first), ask in this session, and only after the person's yes call `record_approval` with their words in `personSaid` and the revisions they saw. Never from an earlier session, never on your own judgment, never a gate you edited. A refused role or a `pending` result: stop and tell them.

- **The Brief and the plan of a feature or a bug are one approval.** Read `get_brief`, show its summary (the Brief revision, the plan revision and its path, what is approved and what is missing), and after her yes send `briefRev` and `planRev`. `approve.no_plan`: no plan is declared yet, so call `sw-plan` first. A refusal as out of date (`stale.revision`) means the Brief or the plan moved: read it again and show it again.
- **The human review of the pull request.** Its path depends on `get_context.codeHost`.
  - **Unconnected** (`codeHost` is null): ask her, in her language, "o PR está aprovado?" and record `record_approval` of kind `pull_request` with her words, then merge. Her approval or her merge on the host is her review too: say it, merge or read the merge, and record the `merged` evidence.
  - **Connected to GitHub**: ask "o PR está aprovado?" and record `record_approval` of kind `pull_request` with her words, or read her approval or merge on GitHub. You never merge on GitHub yourself: when her yes completes the human review, the server merges an obvious pull request. After `record_approval`, read `merge` in the answer:
    - **`merged`**: read `get_item` until the item is Done.
    - **`not_merged` with `checks_pending`**: tell her the server merges when the checks turn green; read `get_item` until Done, or until a refusal appears in its history, and say that refusal.
    - **`behind_base` or `head_moved`**: tell her. Bring the branch up to date only if she asks, by sw-develop's rules (merge the base, never rebase); after her yes again, record it again: the merge is tried again.
    - **`permission_missing`**: tell her to accept the App's new permissions on GitHub (the installation's settings), then record her yes again.
    - **`github_unavailable`, `rate_limited`, `mergeability_unknown` or `merge_in_progress`**: record the same yes once more after a minute; if it is still not merged, tell her.
    - **Any other reason** (`checks_failed`, `changes_requested`, `conflict`, `blocked_by_github`, `rebase_not_allowed`, `not_open`, `not_items_pull_request`, `no_pull_request`, `merge_refused`): tell her the reason in her words; the merge is hers on GitHub, and you never merge on GitHub.
    - Never record `merged`, and do not call `merge` while the server can move the item: read `get_item` until the item is Done. If it is not Done after a minute and holds no verified `merged`, ask her to use "Conferir agora" (Settings, Repository). If it holds a verified `merged` and another gate or a block holds it, tell her the `nextAction`; once that is cleared, call `complete_transition` `merge` with no evidence.
- **Cancel**: an agent's `update_item_state` `cancel` needs her words in `personSaid`; without them it waits for her on the web.

## Replan mode

When the approved plan no longer serves (an architectural deviation, a review "back to plan", new approved text in the Brief):

- Read the Spec as it stands and the reason. Change only what changed.
- Add tasks; edit a task not yet started. Never untick a done task and never rewrite one that has a commit: the correction is a new task.
- Record why with `log_progress` `deviations`, `type: plan`, what changed and what it replaces.
- Commit, validate again, declare the plan again (a new digest raises the plan revision, and the old approval is out of date), offer the plan review, and ask the one approval again: the old one does not cover the new plan.

## Red flags: stop

- A Scenario with no criterion, or a criterion with no Scenario.
- A task with no done command, or with a test after the code.
- A path, function or table cited without being opened.
- A choice taken for the person that was theirs.
- A done task unticked or rewritten in a replan.
- The plan approved by you.

## Never

Write code or tests; start `sw-develop` before the person approves the Brief and the plan; approve for a person; invent a rule, value or actor; create an ADR folder; untick a done task.
