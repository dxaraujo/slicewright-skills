---
name: sw-ceremonies
description: "Prepares, never runs, a Slicewright sprint review or retrospective - the numbers, the cycle's lessons crossed with the team's rules, reserve against consumed. Use when the person says \"prepare the review\", \"prepare the retro\", \"numbers for the sprint review\", \"lessons of the sprint\"."
metadata:
  kitVersion: "6.1.0"
  contractMajor: "6"
---

# Ceremonies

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

## Steps

1. `get_sprint` (leave `sprint` out for the one in progress): goal, dates, capacity and reserve, the items with status and who added what after the start.
2. `get_dashboard` for throughput, rework, lead time and blocked items.
3. `search_items` for the items worth discussing (blocked, returned, outside the sprint).
4. Compare the reserve with what was consumed, and say by how much.
5. Take the lessons recorded while the sprint ran and cross them with the team's rules you read at the start. Mark each lesson that is already a rule; the others are the candidates to discuss.
6. Give the person a short sheet: numbers, items to talk about, lessons with the ones already adopted marked. The team meets on the web.

## Advice on lessons

When a lesson is a mechanical error (a format, a forgotten step, a typo, a missing registration), advise a check (lint, test, hook) instead of a rule: a check catches it every time and a rule depends on being remembered. Keep rules for judgment.

## Never

Conduct, open or close a ceremony: they are live, by people. Invent a number the server did not give.
