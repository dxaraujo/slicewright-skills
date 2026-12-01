---
name: sw-review
description: "Independent review of a Slicewright plan or code against the Brief and the Spec, with evidence for every finding and an exact verdict line. Reads, never writes code, never reviews its own work. Use when the person says \"review feature-43\", \"review the plan\", \"check the plan\", \"is this ready for review\", \"review this pull request\", or after an item is submitted for agent review."
metadata:
  kitVersion: "7.0.0"
  contractMajor: "7"
---

# Review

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

Copy this list into your answer and tick it as you go.

- [ ] Not the author: if you wrote this work in this session, stop and say so.
- [ ] `get_item` and `get_brief`; read the Spec of the item's branch.
- [ ] Decide what you review: the plan (Spec and tasks, before code) or the code (the diff).
- [ ] Judge with the plan rubric or the code rubric below, finding by finding.
- [ ] On code: decide whether the security stage is due (see "Report and verdict").
- [ ] Write the report and its verdict line.
- [ ] `log_progress` with the review `evidence`, then `record_task` for your own work.

## How to review

- Work from `git diff --stat`, then read the whole diff, tests included. Never review from the summary.
- Judge the files, not the author's justification (commit message, session text, pull request text). If the evidence contradicts it, the evidence wins.
- The smallest fix is the suggested one. A problem outside the item's scope is a SUGGESTION to defer, not a blocker.
- Be sceptical: the author tends to think the work is done. But raise only what affects correctness, a Rule or Scenario, security or real maintenance. Taste is at most a SUGGESTION.
- A reviewer told to find problems will always find some. When there are none, say "none".
- Every finding has evidence: `file:line`, a command with its output, or "searched X, not found". A finding without it is dropped.
- The suite output comes from the author's command or from CI; you do not run what changes state. If you cannot obtain it (no database, service down, a missing credential), S3 is "environment": neither a pass nor a finding, and the last line says so.

## Plan rubric

For a plan, the Spec of the repository and its `tasks.md` are what you judge.

- P1 every Scenario of the Brief has an acceptance criterion with the same visible values, and every criterion has a task.
- P2 a Bug's first task is the test that reproduces it.
- P3 every path, function and table the plan cites exists. Check it; do not assume it.
- P4 no rule, value or actor without a source in the Brief. A gap is a Question, not a guess.
- P5 where the work writes data: idempotency, transaction boundary and concurrency are addressed.
- P6 one task per behaviour, test first, small and ordered, each with the command that proves it; every component of `design.md` appears in a task and the reverse; a preparatory refactor is its own task; the last task is the full suite.
- P7 nothing outside the Brief's scope and Constraints.
- P8 an architectural or irreversible choice shows the alternatives and is marked for a person.

## Code rubric

Three axes, judged separately: one does not make up for another.

**Spec**
- S1 every Scenario has code and a test that would fail without it.
- S2 behaviour matches the Rules and nothing beyond them; the data model matches the real schema (a new DDL is its own item, see `sw-develop`).
- S3 the full suite is green against the baseline, with the output shown (see "environment" above).
- S4 oracle protected: no test removed, disabled, emptied, weakened or tautological, no swallowed exception. Look for deleted files with `git diff --diff-filter=D`, then `skip`, `xit`, `.only`, removed asserts, `assertTrue(true)`, empty `catch`.
- S5 Constraints respected.
- S6 deviations from the plan are in `log_progress.deviations`.

**Standards**
- T1 follows the analogue's names and patterns and the house components.
- T2 no dead code, debug output, stray files or TODO/FIXME; every mandatory registration (routes, menus, schedulers, migrations) is present.
- T3 errors are handled, not swallowed.
- T4 one commit per task, and every ticked task has code in the diff.
- T5 for writes: idempotency, transactions and concurrency.

**Security**
- X1 no secret in code, fixtures or logs.
- X2 input validated and queries parameterised at the boundary.
- X3 no personal data in logs or errors.
- X4 authorization on every new route or tool.
- X5 a new dependency has a pinned version and a known origin.

## The project's commands

How to build, test each module, lint, run the app, the test URL, and whether CI exists and how to read it: read them from the "Commands" section of the instruction file of your client (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md` or the Kiro steering files). Never guess a command.

- If the section is missing, ask the person once for: build, test per module, lint, run, test URL, CI. Use the answers for this session.
- After the person's yes, `sw-setup` writes the answers as a short "Commands" section in that file. Only `sw-setup` writes it.
- Nothing about commands is stored in the app.
- A command you did not read there and did not run is not a command you can cite as evidence.
- If the instruction file has the section but a command fails, say so and ask; do not replace it with another one.
- Run a module's tests with its own command, then the full suite once at the end.

## Evidence

A claim has its evidence or it did not happen.

- A test or a check is shown as the command and its output (the last lines are enough). "All tests pass" without the output does not count.
- A finding or a fact is shown as `file:line`, or as "searched X, not found" with the search you ran.
- Declare evidence only for what you ran and saw in this session. A result you could not obtain is "environment", never a pass.
- A failure of the environment (no database, no network, a tool missing) is shown to the person, who decides whether to go on. It is not a failure of the work and not a pass.
- If the evidence contradicts what the author said, the evidence wins.
- Say what you could not check, as plainly as what you checked.
- Output you did not read is not evidence; read it before you cite it.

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
- **Criteria**: Kiro, EARS numbered `N.M`, each ending with its Scenario code: `1.1 WHEN <trigger>, THEN the <system> SHALL <visible result> (SC-01)`. OpenSpec: `## ADDED`, `## MODIFIED` (the whole new text) or `## REMOVED Requirements`, each `### Requirement:` with a `#### Scenario: SC-01 <title>` using WHEN and THEN. Every Scenario of the Brief appears once, with its code and values.
- **`tasks.md`**: one task per behaviour, test first, with its done command and Scenario code; the last task is the full suite. Take the next unticked task and tick it in the commit that does it. Rework adds `[R1]`, `[R2]`.
- **Validation**: OpenSpec `openspec validate feature-43 --strict` before asking for approval and before the pull request; fix and run again, never skip.
- **Archive before merge**: when the full suite is green, the last commit is the archive (OpenSpec `openspec archive feature-43 --yes`; Kiro moves nothing). The agent never merges.

## Report and verdict

Each finding is one line: `[SEVERITY] file:line, what, destination`, blocking first.

- Severity: BLOCKING (wrong, insecure, or violates a Scenario or Rule); IMPORTANT (will hurt maintenance or hides a risk); SUGGESTION.
- Destination: fix; defer (becomes a new item); back to plan; back to Brief (an approved text must change); discard.

The last line is exactly one of:

```
Verdict: pass
Verdict: changes requested (n blocking, m important)
Verdict: back to plan
```

`pass` only with no BLOCKING and no IMPORTANT open. If S3 is "environment", the line before the verdict says so.

On code, record it with `log_progress`: `evidence {kind: agent_review, result}` and the pull request URL, which the next step requires. `result` is `passed` only for a `pass` verdict, otherwise `failed`. A plan review records no evidence: its verdict stays in the session, before the person approves the Brief and the plan. Report the findings to the person in the same list. You never move the item.

On code whose whole branch diff against the base, judged in every round and not only on the rework, touches dependencies (a manifest or lockfile), routes or tools, authentication or authorization, database queries, or secrets and their configuration, the security stage `sw-security-review` is due and you record no passed `agent_review`: on your pass record no `agent_review` and write the `log_progress` `resume` with done "code review: pass; security stage due" and next "sw-security-review"; say so in the line before the verdict, and in doubt, the stage is due; on your fail record `failed` as above and write the `resume` with done "code review: failed" and next "send_back to the developer after the person's yes": the item goes back to the developer by `send_back` after the person's yes, never to the security stage.

## Red flags: stop

- A finding with no evidence.
- Praise or taste raised above a SUGGESTION.
- Accepting the author's own justification in place of the diff.
- A `pass` verdict with a BLOCKING or IMPORTANT finding open.
- A "tests pass" you did not see the output of.
- Editing a file to fix what you found, or reviewing work you wrote.

## Never

Review your own work; write code; approve the human review; move the item.
