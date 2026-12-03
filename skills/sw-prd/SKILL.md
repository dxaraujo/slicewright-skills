---
name: sw-prd
description: "Writes the PRD of a Slicewright Epic after its pitch is accepted - objectives, actors, rules with their source, Scenarios, out of scope - as the summary in the app and the Spec file in the repository. Use when the person says \"write the PRD\", \"specify the epic\", or an Epic is in Specifying."
metadata:
  kitVersion: "8.1.0"
  contractMajor: "8"
---

# PRD

## Before anything

1. Call `get_context`. Compare the major of its `contractVersion` with this kit's (8). If they differ, stop with one line: "This kit is for contract 8.x; the server speaks <its version>: install the kit tag of the server's major (`npx skills add dxaraujo/slicewright-skills@v<major>.x.y`)." Do nothing else.
2. Follow `rules` from `get_context`: they are what the team adopted from its lessons.
3. Speak to the person in their language (the profile language from `get_context`, or the project's).
4. Every call carries `origin: {agent, skill}`: your client's name and this skill's name. It is declared, never used to authorize.
5. Never write, print or ask for the token. It lives only in the environment variable `APP_MCP_TOKEN`.
6. `get_item` lists every transition from the item's status with its gates and a `nextAction` for each blocked one. Follow it; never hard-code the road of a status. A gate that is `pending` needs a person: stop and tell them.
   Approvals and state changes are always a person's, whatever the item's Autonomy: record one only after the explicit yes of the person operating; on an autopilot item with no one in the session, stop at the gate.
7. A write that fails (an MCP call or a file) is said to the person and stops the phase. Never go on as if it were recorded.
8. If what this skill needs from an earlier phase is missing (a Brief, a Spec, a plan, a branch), name the skill that produces it and stop.

## Steps

Copy this list into your answer and tick it as you go.

- [ ] `get_item` and `get_brief` of the Epic in Specifying: the approved pitch is the input.
- [ ] `record_task` start.
- [ ] Search the current requirements (below), research (`_research`) and interview (`_interview`).
- [ ] Write the sections with `update_brief` (`set_text`): objectives, actors, rules, out_of_scope.
- [ ] Write the Spec file in the repository, on the item's branch.
- [ ] The checklist (below).
- [ ] Show the PRD and ask for approval; after it, `accept_prd`.
- [ ] `record_task` finish and `log_progress`.

## Writing rules

- Never invent a rule, a value or an actor. A gap goes to Questions in the Brief, with your recommendation, and the PRD says "see Question".
- Every requirement cites its source in the Brief: the pitch, a person's answer or a document. A requirement with no source is removed or becomes a Question.
- The PRD says what and why. It carries no file path, class name, table or SQL: that is the plan's, later.
- Each requirement has at least one Scenario (Given, When, Then, real values, a code `S-01`).
- Out of scope repeats the pitch's no-gos and adds what the interview closed.

## The similar current requirement

Search the repository's current specs (`openspec/specs/`, `.kiro/specs/`, the docs) for a requirement that says the same. Mark each requirement as new, changed or removed and what it touches. With no specs in the repository, do not search.

## Checklist before approval

- [ ] Every requirement has a source and at least one Scenario.
- [ ] Every Scenario answers to a requirement.
- [ ] No file path, class, table or SQL.
- [ ] Every gap is a Question; none is filled with a guess.
- [ ] Out of scope is written.

Show the checklist, ticked, with the PRD.

## Approval

Show the PRD whole and ask for approval. After the person approved, `accept_prd` (to Slicing) with `complete_transition`. `get_item` says whether its gates pass.

## Approvals are the person's

Never approve for a person. Show what is to be approved (read it first), ask in this session, and only after the person's yes call `record_approval` with their words in `personSaid` and the revisions they saw. Never from an earlier session, never on your own judgment, never a gate you edited. A refused role or a `pending` result: stop and tell them.

- **The Brief and the plan of a feature or a bug are one approval.** Read `get_brief`, show its summary (the Brief revision, the plan revision and its path, what is approved and what is missing), and after her yes send `briefRev` and `planRev`. `approve.no_plan`: no plan is declared yet, so call `sw-plan` first. A refusal as out of date (`stale.revision`) means the Brief or the plan moved: read it again and show it again.
- **The human review of the pull request.** Its path depends on `get_context.codeHost`.
  - **Unconnected** (`codeHost` is null): ask her, in her language, "o PR está aprovado?" and record `record_approval` of kind `pull_request` with her words, then merge. Her approval or her merge on the host is her review too: say it, merge or read the merge, and record the `merged` evidence.
  - **Connected to GitHub**: ask "o PR está aprovado?" and record `record_approval` of kind `pull_request` with her words, or read her approval or merge on GitHub. After her yes, merge on GitHub. Never record `merged`, and do not call `merge` while the server can move the item: read `get_item` until the item is Done. If it is not Done after a minute and holds no verified `merged`, ask her to use "Conferir agora" (Settings, Repository). If it holds a verified `merged` and another gate or a block holds it, tell her the `nextAction`; once that is cleared, call `complete_transition` `merge` with no evidence.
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

## Never

Approve the PRD; invent a rule, value or actor; put a file path or SQL in the PRD.
