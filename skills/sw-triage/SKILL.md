---
name: sw-triage
description: "Registers a new work item in Slicewright with the minimal fields of its kind, checks for duplicates, and proposes a type and a size for a person to confirm. Use when something should be tracked: an idea, a bug, a request, \"register this\", \"open an item for\"."
metadata:
  kitVersion: "9.0.0"
  contractMajor: "9"
---

# Triage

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

## Steps

1. Call `search_items` with the words of the title to find a duplicate. If an open one exists, tell the person and stop. If it is a closed item, go on and create a new one that cites its origin (`derivedFrom`).
2. Gather the minimal fields in one round, with a recommendation for each, so that "yes" accepts all (below).
3. Write a title and a description in the person's words and who asked. Never put customer data in a title or description.
4. Call `create_items`. The item is born without a type, in New: you never choose the type or the size. Creating items needs the operator's yes; on an item whose Autonomy is autopilot do not call it: record the suggestion as a deviation or a Question for a person to decide.
5. Read it back with `get_item` and tell the person its reference.
6. Propose, in words, the type (epic, feature, bug, task or request) and, for a feature, a bug or a task, the size (S, M or L) you would suggest, with the reason; an epic and a request have none. The type decides the flow: a task goes from New straight to Ready, a feature or a bug is refined, planned and approved first. A person triages: they accept it on the web.

## Minimal fields

- Any item: title, what is wanted or wrong, who asked, why it matters.
- A bug: the steps, what happens (actual), what should happen (expected), and whether it was reproduced. Reproduce only when it is cheap; otherwise say it was not.
- A request: who asks, what they need and by when, if there is a date.
- An idea or an epic: the problem, who has it, and what exists today.

Ask only for what is missing. A field the person does not know is written as unknown, not guessed.

## Never

Set the type or the size; create items without the operator's yes; put customer data in an item; drop a duplicate of a closed item without citing it.
