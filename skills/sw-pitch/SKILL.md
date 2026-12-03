---
name: sw-pitch
description: "Shapes a Slicewright Epic into a one-page pitch of five parts - problem, appetite, solution sketch, rabbit holes with no-gos, and out of scope - by interview and research, for Product to bet on. Use when the person says \"pitch this epic\", \"shape the epic\", \"write the pitch\", or an Epic is Accepted and needs a bet."
metadata:
  kitVersion: "8.1.0"
  contractMajor: "8"
---

# Pitch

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

1. `get_item` and `get_brief` of the Epic. If it is Accepted, start with `start_shaping` (`complete_transition`).
2. `record_task` start. Research the area the Epic touches (`_research`) and interview the person (`_interview`) until the five parts are clear. Each research source becomes a reference link of the Epic (`update_item_state` `reference`); the findings go into the pitch (the sketch, the rabbit holes).
3. Write the pitch with `update_brief` (`pitch.*`), one page in all. A part a person wrote gets yours as a proposal, never an overwrite.
4. `record_task` finish. Tell the person the pitch waits for them.

## The five parts

- Problem: who suffers, when, and what they do today. One short paragraph with a real case.
- Appetite: the investment limit in weeks. It is a ceiling the team accepts, not an estimate of the work.
- Solution sketch: the main elements and how they fit, rough enough to leave room, concrete enough to bet on. No file paths, no design.
- Risks (rabbit holes) and no-gos: what could swallow the time and what the team will not do about it.
- Out of scope: what a reader might expect and will not get.

## Rules

- A rule or a number without a source stays a Question in the Brief, with your recommendation.
- A part that already fits in size L is a feature, not part of an Epic: say so and suggest `sw-refine`.
- The bet is Product's decision on the Epic's page (recorded by a person) and it moves the Epic to Specifying. You never move it and never record it yourself. Read the status with `get_item` later.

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

Place the bet; invent a fact (a Question instead); write the appetite as an estimate.
