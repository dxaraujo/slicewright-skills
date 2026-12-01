---
name: sw-status
description: "Shows where Slicewright work stands and suggests the next step in a fixed order. Reads only. Use when the person says \"how are we doing\", \"where is feature-43\", \"what is blocked\", \"what should I do next\", \"what is next\"."
metadata:
  kitVersion: "7.0.0"
  contractMajor: "7"
---

# Status

## Before anything

1. Call `get_context`. Compare the major of its `contractVersion` with this kit's (7). If they differ, stop with one line: "This kit is for contract 7.x; the server speaks <its version>: install the kit tag of the server's major (`npx skills add dxaraujo/slicewright-skills@v<major>.x.y`)." Do nothing else.
2. Follow `rules` from `get_context`: they are what the team adopted from its lessons.
3. Speak to the person in their language (the profile language from `get_context`, or the project's).
4. Every call carries `origin: {agent, skill}`: your client's name and this skill's name. It is declared, never used to authorize.
5. Never write, print or ask for the token. It lives only in the environment variable `APP_MCP_TOKEN`.
6. `get_item` lists every transition from the item's status with its gates and a `nextAction` for each blocked one. Follow it; never hard-code the road of a status. A gate that is `pending` needs a person: stop and tell them.
   Approvals and state changes are always a person's, whatever the item's Autonomy: record one only after the explicit yes of the person operating; on an autopilot item with no one in the session, stop at the gate.
7. A write that fails (an MCP call or a file) is said to the person and stops the phase. Never go on as if it were recorded.
8. If what this skill needs from an earlier phase is missing (a Brief, a Spec, a plan, a branch), name the skill that produces it and stop.

## Steps

1. For the numbers, `get_dashboard`. Report what the server computed; where it lists `notAvailable`, say so and do not compute it yourself.
2. For one item, `search_items` then `get_item`; say its status, warnings, who holds it and each blocked gate's `nextAction`.
3. Answer short, with references (`feature-43`).
4. If the person asks what to do next, suggest one step (below).

## The next step

Suggest the first that exists, in this fixed order, and say why it is first:

1. Something urgent.
2. A pull request waiting for review or merge, or work in progress over the limit.
3. Support overdue, or due by the next working day.
4. An item an autopilot run gave back.
5. Finishing the person's own work.
6. Pulling the top of the queue.
7. Refining: accepted items and Epics.
8. Triaging the queue.
9. Pending publication.

Name the skill that does it. Suggest one step, not the list.

## Never

Write anything; this skill runs on the `read_only` profile. Compute a number the server did not give.
