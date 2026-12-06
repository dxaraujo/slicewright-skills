---
name: sw-refine
description: "Refines an accepted Slicewright Feature or Bug into a Brief a person can approve - Rules, Scenarios (Given, When, Then, with real values), Constraints and Questions - by interview and research, with Example Mapping for sizes M and L. Use when the person says \"refine feature-43\", \"detail this item\", \"write the scenarios\", \"what are the rules of this bug\", or an item is Accepted and not yet Ready."
metadata:
  kitVersion: "9.3.0"
  contractMajor: "9"
---

# Refine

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

You turn an accepted item into a Brief: what and why, in the app. You write no code and no Spec file here. Every rule, value and actor has a source: the person, the code or an existing document. A gap is a Question, never a guess.

## Steps

Copy this list into your answer and tick it as you go.

- [ ] `get_item` and `get_brief`. A record marked `needsReview` depends on something that changed: ask before relying on it.
- [ ] A Feature with a parent Epic: read the Epic's pitch first (`get_brief` of the parent Epic), so the interview starts from what the bet approved.
- [ ] `record_task` start (your own work).
- [ ] Search the current requirements (below).
- [ ] Research the touched code (`_research`), only to ask better questions.
- [ ] Interview (`_interview`), in rounds, until the frontier is empty or the person says "enough".
- [ ] Example Mapping, for M and L.
- [ ] Write the Brief with `update_brief` (`add`).
- [ ] Size and splitting.
- [ ] Show the whole Brief, say that the plan comes next, then hand over to `sw-plan`.
- [ ] `record_task` finish and `log_progress`.

## The similar current requirement

Before you write a requirement, search the repository's current specs (`openspec/specs/`, `.kiro/specs/`, the docs) for the same behaviour. Mark each Rule you write as new, changed or removed, and say what it touches. If the repository has no specs, do not search: say so once and go on.

## Example Mapping (M and L)

Before the Scenarios of a size M or L item, lay out cards and show them to the person:

- Rule cards: one sentence each, in the person's words.
- Example cards: a concrete case under a rule, with real values (a name, an amount, a date).
- Question cards: what nobody could answer. Each becomes a Question in the Brief.

Many question cards, or a rule with no example, mean the item is not ready. Say so; do not hide it behind Scenarios.

## Scenarios

- Given, When, Then. The Then is visible and checkable by someone who did not write it: a value on a screen, a status, a field, a response.
- Real values from the examples, never "a valid user" or "some amount".
- Each Scenario has a code `S-01`, `S-02`. A code is never renumbered, not even after one is removed: the Spec and the tests cite it.
- One behaviour per Scenario. A Scenario with "and then" twice is two.
- Every Rule has at least one Scenario, and every Scenario answers to a Rule.

## Constraints and Questions

- Constraints: what the work must not break (a contract, a screen, a limit). Each cites where it comes from.
- Questions: every gap, with your recommendation and the reason. A design choice is not the Brief's: leave it to the plan. A choice only the person can make is a Question with your recommendation: the person answers on the web.
- Open Questions block the next step: tell the person which ones and that they answer on the web.

## Size and splitting

- Propose the size (S, M or L) with the reason. A size over L means split it into smaller Features, or make it an Epic if the parts are separate deliveries: tell the person, who decides.
- A large doubt is not a size. A doubt that research can answer means research; one that only trying can answer means a prototype. Never an Epic for a doubt: only size makes an Epic.
- A prototype counts only when the client approved it; one nobody approved is not a source.
- If you split, each part keeps the Scenario codes it takes and gets its own Brief.

## Writing

- `update_brief` `add`: Rules, Scenarios, Constraints (restrictions and out of scope) and Questions.
- Each source (a page or a file) becomes a reference link: `update_item_state` with `reference` `{ add: { title, url } }`.
- Never invent a rule or a value. On an item whose Autonomy is autopilot add only Questions.
- Read the Brief back with `get_brief` before you show it.

## Approval

When the Brief is complete, show it whole and hand over to `sw-plan`: the item is in Accepted, the plan is written and declared there, and the person approves the Brief and the plan together (one approval). Only then `refine_to_ready` (Accepted to Ready) with `complete_transition`; `get_item` says whether its gates pass, the Definition of ready included, which blocks. A gate that is `pending` needs a person: stop and tell them. A task has no Brief and no refinement: it goes from New to Ready at triage.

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

## The interview

Build a decision tree of the touched area only, in this order, so that an answer above changes the questions below: scope, actors, behaviour, exceptions, data, integrations, non-functional, out of scope.

- A fact that has a source is found by research, never asked of the person.
- Ask only the frontier: at most 5 questions per round, numbered, each with your recommendation and its reason, so that "yes" accepts all of them.
- A vague answer means the recommendation stands, attributed to the person. An answer by number leaves the other questions open.
- A message that does not answer the question confirms nothing. "Yes" to "A or B" chooses neither; "either one" is an answer, and the recommendation stands. The recommendation holds only when the yes covers all of them.
- "Enough" sends what remains to Questions in the Brief.
- With no person in the session, ask nothing: write Questions.

## Research before planning

Read the code before you write anything about it. Facts only: no plan, no opinion.

1. Write 3 to 7 questions you need answered before opening the code.
2. Then read, in this order: the structure of the area; the current flow; one or two analogues read end to end with their tests; what can be reused; the data; the tests; the documentation.
3. Every fact has `file:line`. What you looked for and did not find goes in a section "Not found".
4. A fact that has a source is found, never asked of the person.
5. Keep the notes to about 150 lines, in the progress log (`log_progress` resume), not in a new file. List each source with a title and a URL or a path in the repository: the skill records it as a reference link of the item (`update_item_state` `reference`). The findings go where they are used: Questions and Rules in refinement, the pitch of an Epic, `design.md` at plan time.
6. Stop when the questions are answered; do not read the whole repository.
7. Say where a fact is uncertain instead of filling the gap.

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

## Red flags: stop

- A Scenario with a Then nobody could check.
- A value you made up to fill a Scenario.
- A Scenario code reused or renumbered.
- A rule with no source and no Question.
- "Yes" taken as approval of something the person did not read.

## Never

Approve the Brief; add anything but Questions on an item whose Autonomy is autopilot; invent a rule or a value; renumber a Scenario code.
