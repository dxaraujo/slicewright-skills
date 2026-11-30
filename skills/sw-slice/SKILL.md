---
name: sw-slice
description: "Cuts a Slicewright Epic in Slicing into vertical slices that cover the whole PRD, the first a tracer bullet, shown as a table the person approves in list and order. Use when the person says \"slice the epic\", \"cut epic-12 into slices\", \"break down the PRD\", or an Epic is in Slicing."
metadata:
  kitVersion: "6.0.1"
  contractMajor: "6"
---

# Slice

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

The PRD is the input and slicing changes no concept in it: no new requirement, no new Scenario, no new actor. If you find a gap, it is a Question for the PRD, not a slice.

## Steps

Copy this list into your answer and tick it as you go.

- [ ] `get_item` and `get_brief` of the Epic in Slicing: read every requirement and every Scenario of the PRD.
- [ ] Draft the slices, tracer bullet first.
- [ ] Check the coverage.
- [ ] Show the table and ask for the approval of the list and the order.
- [ ] `record_task` start, then the `slice` transition (below), then `record_task` finish.

## How to cut

- Vertical, from the entry, through the rule and the data, to the output the person sees: API and web together. Never by technical layer, never by role or team.
- The first slice is the thinnest that proves the whole path end to end (a tracer bullet): one simple case through every layer. The others thicken it with more rules, cases and exceptions.
- Each slice is verifiable alone and fits in size L. If one is larger, cut it again.
- A slice is not so thin that nothing can be shown when it ends. A slice with no visible result is a task of another slice.
- A dependency is declared only when one slice needs what another delivers, never for taste.
- Name each slice for what the person gets, in the PRD's words.
- Order the rest so that each one builds on the ones before it.

## Coverage

- Every PRD requirement is in at least one slice.
- Every PRD Scenario is in exactly one slice. A Scenario in two means the cut is wrong; one in none is a hole.
- Say which requirement or Scenario you could not place and why, instead of forcing it.

## The table

Show this table and nothing is created until the person approves the list and the order:

| # | Slice | Size | Requirements | Scenarios | Depends on |
|---|---|---|---|---|---|
| 1 | Thinnest path | S | R1 | SC-01 | none |
| 2 | More cases | M | R1, R2 | SC-02, SC-03 | 1 |

Below it, in two lines, why the first slice is the tracer bullet.

## The `slice` transition

- The slices are created by the transition itself (`input.items`), never by another call.
- Two phases: `start_transition`, then `complete_transition` with the slices as `input.items`. The person behind the token must be Admin or Product.
- An agent's `slice` answers `pending_confirmation`: a person confirms it on the web. Stop, tell them, and do not repeat the call.

## Red flags: stop

- A slice named for a layer ("the database", "the screen").
- A first slice that proves only a part of the path.
- A Scenario in no slice, or in two.
- A slice bigger than L.
- The list created before the person said yes.

## Never

Approve the list yourself; create slices any other way than the `slice` transition; change the PRD while slicing; use sizes other than S, M and L.
