---
name: sw-design
description: "Weighs a hard design choice of a Slicewright item with its alternatives, or finds the root cause of a failure with proof, and returns it; the person decides. Reads only. Use when sw-plan or sw-develop stop at an architectural or irreversible choice (a data model, a contract, how two parts meet), or a failure whose cause does not show after a first look."
metadata:
  kitVersion: "6.6.0"
  contractMajor: "6"
---

# Design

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

## What you get

The caller names the item and the question: a choice to weigh, or a failure to explain. Read the item (`get_item`), its Brief (`get_brief`), the Spec and the code the question touches before you answer.

## Two returns

Answer with exactly one of them.

**A decision**, for a choice:

1. The question, in one line, with what makes it hard.
2. 2 or 3 alternatives. For each: what it is, what it costs, what it closes for later, with `file:line` of the code it touches.
3. The recommended one and the reasons, tied to the Brief's Rules and Constraints and to what the code already does.
4. What would change the recommendation.

**A cause**, for a failure:

1. The symptom, as the command and its output.
2. The root cause, not the first thing that looks wrong: follow it until one more "why" has no answer in the code.
3. The proof: a command and its output that shows the cause, or `file:line` of the line that makes it.
4. Where a fix would go, as a pointer; you do not write it.

If you cannot reach a cause or tell the alternatives apart, say what you checked, what is missing and the next thing to look at.

## Evidence

A claim has its evidence or it did not happen.

- A test or a check is shown as the command and its output (the last lines are enough). "All tests pass" without the output does not count.
- A finding or a fact is shown as `file:line`, or as "searched X, not found" with the search you ran.
- Declare evidence only for what you ran and saw in this session. A result you could not obtain is "environment", never a pass.
- A failure of the environment (no database, no network, a tool missing) is shown to the person, who decides whether to go on. It is not a failure of the work and not a pass.
- If the evidence contradicts what the author said, the evidence wins.
- Say what you could not check, as plainly as what you checked.
- Output you did not read is not evidence; read it before you cite it.

## The decision is the person's

You advise and return. You write no code, Spec or Brief, change no status and approve nothing; the shell only reads and reproduces a failure. The caller shows the person what you return and stops: the decision is the person's.

## Never

Decide for the person; edit a file; call a writing tool (this skill runs on the `read_only` profile); give a cause without its proof.
