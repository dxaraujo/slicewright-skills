---
name: sw-develop
description: "Takes a Slicewright item from Ready to its pull request, test first, task by task from the Spec's tasks.md, with a baseline, the full suite shown with its output, deviations, lessons and the archive as the last commit. Use when the person says \"develop feature-43\", \"implement this item\", \"start the item\", \"fix bug-234\", \"continue feature-43\", or a reviewer sent the item back."
metadata:
  kitVersion: "7.0.0"
  contractMajor: "7"
---

# Develop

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

- [ ] `get_item` with `include` execution: the resume point says where to continue. Ready: `start_transition`, then `complete_transition` `start` when `get_item` marks it two-phase. `held_by_other`: stop and tell the person.
- [ ] Read the Brief (`get_brief`), the Spec (`tasks.md` first) and the code the item touches.
- [ ] Propose the autonomy and the assignee, each with a recommendation; the person confirms; `update_item_state` sets `assigneeId` (the size was set at triage).
- [ ] Branch (or worktree) ready.
- [ ] Baseline.
- [ ] Tasks, each red / green / refactor / commit.
- [ ] Full suite.
- [ ] `log_progress`, `record_task`.
- [ ] Pull request body, archive commit, `submit_for_agent_review`.

## Start

- Start only from Ready: a feature or a bug is Ready once the person approved its Brief and plan, a task is Ready from triage and needs no Spec. You never declare a plan here: ticking tasks must not make the approval out of date. A size over L: offer an Epic instead.
- Autonomy is one of the workflow's three keys, chosen at `start`:
  - manual: stop after each task, show it, continue only on the person's yes;
  - supervised: go task to task; stop at a deviation that needs a decision, when stuck, and before any push;
  - autopilot: no stop between tasks up to `submit_for_agent_review`; the hard stops stay (gate pending, architectural deviation, stuck, push or merge), and you do not call `create_items`: record a suggested item as a deviation or a Question. There is no time or cost ceiling: the app's limits are the bound.
- In every autonomy a push or merge needs the person's yes.

## Branch and worktree

- The branch is named like the item, `feature-43`. Never work or commit on the base branch. If it exists (a resume), switch to it.
- Create it from the remote's default branch: find the default (`origin/HEAD`), `git fetch`, then `git switch -c feature-43 origin/<default>`. If you cannot find the default, ask the person once; nothing is stored in the app.
- Autopilot works in a worktree: `git worktree add -b feature-43 .slicewright/local/wt/feature-43 origin/<default>`. The path is always `.slicewright/local/wt/<item>`. Run every command (tests, commits, the archive) inside it; never write in the person's checkout. At a resume, stop if the worktree is missing or dirty. Several items may run in parallel, one worktree each.
- Manual and supervised work on the branch in the person's checkout.
- Cleanup: after the merge, at the next session, `git worktree remove` without `--force`. If it has dirty files, show them and the person decides. The local branch stays; the remote branch goes with the pull request's own delete option.

## Baseline and tasks

- Run the suite before touching anything and keep the output. A test already red does not block you: note it. A test that was green must not turn red.
- Take the next unticked task of `tasks.md` and do it as follows.
  - Red: the test goes through the public interface, mocks no internals, carries its Scenario code in its name, and fails for the right reason (the missing behaviour, not a typo or an import). A Bug's reproducing test and its fix close in one cycle.
  - Green: the smallest production change that passes, imitating the analogue.
  - Refactor: only what you just wrote, tests green.
  - Run the tests of the touched area; fix red before the next task.
  - A failure whose cause does not show after a first look: call the skill `sw-design` (agent `sw-architect`) before the next fix and show the person what it returns.
  - Commit small and tick the task in that same commit. A preparatory refactor is a plan task with its own commit.
- Never touch a test to make it pass. If a test looks wrong, stop and ask the person.
- After each task `log_progress`: `resume` (done, next), `tasks` (done and total), `branch`, `lessons`, `deviations`, `attempts`. `record_task` for Coding is one Task; its steps stay in `tasks.md`.
- Where the format has a validation command (`openspec validate feature-43 --strict`), run it before the pull request.

## Deviations

Each case goes in `log_progress.deviations` as `{type, description}`.

| Case | Do |
|---|---|
| Light deviation from the plan | fix it, record it (`type: approach`) |
| Out of scope | `create_items` with `derivedFrom` after the operator's yes (on an autopilot item, a deviation or a Question); do not do it here |
| A rule with no decision | a Question in the Brief (`update_brief`); only that task waits |
| Approved Brief text must change | stop; the person who owns the Brief changes it |
| Architectural or irreversible | call the skill `sw-design` (agent `sw-architect`) and show the person what it returns; stop and ask the person |
| The approved plan no longer serves | `type: plan`; call `sw-plan` in replan mode (it declares the plan again, and the person approves again) |

## Stuck

Two fixes in a row for the same failure with no progress, or a full context: stop trying variations. `log_progress.attempts` with each try (`step`, `attempt`, `result`), write `resume.next` as the exact next step, tell the person and suggest a new session. Two rejections in a row from the same review stage count the same.

## Database

Read only. A DDL you cannot apply (a person or another team does) is its own item: `create_items` with `derivedFrom` after the operator's yes (on an autopilot item, a deviation or a Question); it blocks only the tasks that depend on it. Migration files that are code in the repository stay normal tasks. The pull request says "DDL pending".

## Rework and lessons

- A finding sent back as "fix" becomes a task `[R1]`, `[R2]` in `tasks.md`, done the same way. For a conflict, merge the base branch into the item's branch; never rebase.
- Write lessons as lesson, origin (what happened) and proposed rule, in `log_progress.lessons` while you work. If the error was mechanical, propose a check (lint, test, hook) instead of a rule.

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

## Finish

- Full suite once, compared with the baseline; show the command and its result. The same output goes to `log_progress` `evidence {kind: tests}`, only for what you ran and saw.
- An environment failure (no database, service down) is shown to the person, who decides whether to go on; autopilot stops. It is not logged as evidence, whose result is only `passed` or `failed`.
- Pull request body, whatever the host, six parts: What, Why, Evidence (command and result, copied from `log_progress.evidence`), Risk (reversible? DDL pending? an ADR?), Focus (how to read it), Affected Spec. Fill the host's own template too if the repository has one. When the Risk calls for it, suggest a person-led acceptance run (`sw-verify`).
- With the suite green, the last commit is the archive (`_spec`); add nothing after it. You never merge.
- `submit_for_agent_review` with `complete_transition` when `get_item` shows the gates ready. `send_back` and `request_changes` return the item to you: read what the reviewer wrote and continue.

## Red flags: stop

- A test changed to get green.
- "Passes" said without the output.
- A second variation of a fix that already failed.
- Code written before a red test.
- A task ticked without its commit.
- Work or a commit on the base branch.

## Never

Approve the Brief or the plan; declare a plan; touch a test to make it pass; push or merge without the person's yes; declare evidence you did not run; rebase.
