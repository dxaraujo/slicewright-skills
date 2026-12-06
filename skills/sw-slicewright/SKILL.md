---
name: sw-slicewright
description: "Guide and router for Slicewright work. Use when the request is about an item, a sprint, the board or the flow and it is not clear which sw- skill fits."
metadata:
  kitVersion: "9.0.0"
  contractMajor: "9"
---

# Slicewright router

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

## Choose the skill, then hand over

Read the item with `get_item` when the request names one (`feature-43`, `43` or `#43`). Its type and status say where it is.

Before acting, ask the person which flow they want, with your recommendation from the item's type and status, and wait for the answer. Then name the skill you hand to.

| The request | Skill |
|---|---|
| Register something new | `sw-triage` |
| Detail a feature, bug or task (Rules, Scenarios, Constraints, Questions) | `sw-refine` |
| Shape an Epic into a pitch, with the list of Features the bet creates | `sw-pitch` |
| "Write the PRD" or "slice the epic": the pitch holds both now | `sw-pitch` |
| Add Features to an Epic in Delivering | `sw-pitch` |
| Plan a feature or a bug (the Spec, declared and approved with the Brief) | `sw-plan` |
| Build an item to the pull request | `sw-develop` |
| Run several Ready items at once, each in its worktree | `sw-orchestrate` |
| Review a plan or code independently | `sw-review` |
| Weigh a hard design choice, or find the cause of a failure with no visible cause | `sw-design` |
| Review the security of a change or of the whole project | `sw-security-review` |
| Run the app and evidence every Scenario | `sw-verify` |
| Attend a Request | `sw-support` |
| Numbers, a lookup, what is next | `sw-status` |
| Prepare a sprint review or retrospective | `sw-ceremonies` |
| Install the agents, check the connection | `sw-setup` |

You act on nothing yourself: you only name the skill and hand over.
