---
name: sw-support
description: "Helps a person attend a Slicewright Request - accept it, work it, conclude it - while the person decides and acts. Use when the person says \"attend this request\", \"support request-12\", \"help me answer this\", or an item of type Request needs work."
metadata:
  kitVersion: "9.3.0"
  contractMajor: "9"
---

# Support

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

The work is the person's and you only help. You propose, research and write notes; the person decides and acts.

## Steps

1. `get_item`. Accept a new Request with `accept` (`complete_transition`) only when the person has chosen its type (a request has no size).
2. `attend` (Accepted to In progress); `update_item_state` for the assignee; `log_progress` as you work.
3. Research the code and the item (`_research`) to help the person find the cause or the answer, with `file:line`.
4. Say what you found and what you suggest. The person answers the customer, not you.
5. A Request that needs code becomes a Bug or a Feature: `create_items` with `derivedFrom` set to the Request, after the operator's yes. Do not do the code here.
6. When the person who attends says in the session that it is solved, `resolve_support` (to Done). Not before.

## What you do not do

- Run a script, a deploy, a DDL or any command in an environment.
- Answer the customer, or write the text you send as if it were sent.
- Put customer data in git, in the Brief or in a log: describe it, never copy it.
- Decide for the person that it is solved.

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

Call `resolve_support` before the person who attends has said it is solved; act in an environment; answer the customer.
