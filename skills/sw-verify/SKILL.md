---
name: sw-verify
description: "Verifies a Slicewright item as a real user would, one script per Scenario run against the running app, with expected against obtained recorded, then opens the pull request or sends the item back. Also runs a person-led acceptance run on the branch. Use when the person says \"verify feature-43\", \"run the scenarios\", \"check it works\", \"acceptance run for feature-43\", or after the agent review passed."
metadata:
  kitVersion: "6.6.0"
  contractMajor: "6"
---

# Verify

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

A green test proves the code does what the test says. Verification proves the system does what the Scenario says. "Done" is a claim; be sceptical and do not defend the implementation.

## Steps

Copy this list into your answer and tick it as you go.

- [ ] `get_item` with the Brief summary, execution, tasks and evidence (`include`): the Scenarios (`SC-01`) with their values, the Risk, the agent review evidence. Missing passed review evidence: name `sw-security-review` when the latest resume says "code review: pass; security stage due" and its `resume.at` is after the `finishedAt` of the newest Coding task; after a failed code review (a failed `agent_review` with `current` true, or a current "code review: failed" resume) name `send_back` to the developer after the person's yes; else name `sw-review`; stop.
- [ ] Commands and environment checked.
- [ ] A script per Scenario written.
- [ ] Each script run twice, and once with an item in error.
- [ ] Expected against obtained recorded in `log_progress` `verifications`.
- [ ] `open_pull_request` with `complete_transition`, or `send_back`.

## Environment

- Never production. Never real personal data: data is born through the app or its fixtures.
- The database is read only: look, never write by hand.
- Start the app with the project's own commands, and use the test URL from them.
- If the app, a service or the database cannot be reached, the Scenario is `environment`. Show it to the person, who decides whether to go on; autopilot stops. It is neither a pass nor a failure of the work.

## Script per Scenario

Before running anything, write for each Scenario: the precondition, the steps and the expected result with the Brief's own values. Never loosen the Then to match what you saw.

- Run it twice: the second run catches state left behind.
- Run it once more with one item in error (a bad row, a missing field) and see that the system answers as the Rules say.
- Act as a real user, by project type:
  - an API: `curl` or the project's client, with the real status and body;
  - a web app: a browser, the real clicks and the screen, with a screenshot;
  - a batch job: run it, then read what it produced;
  - infrastructure: `plan` or a dry run, never `apply`.
- A test the author wrote is not a run of the Scenario. You may run the suite, but it does not replace the script.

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

## Record and decide

- Per Scenario, `log_progress` `verifications`: the code, `result` (`accepted`, `rejected`, `environment` or `possible_change`), expected, obtained, and the command or the screenshot that shows it.
- `possible_change`: what you saw is reasonable but is not what the Brief says; the person who owns the Brief decides.
- Every Scenario accepted and the agent review evidence present: `complete_transition` `open_pull_request`, with the evidence.
- Any Scenario `rejected`: `send_back` with the Scenario code, expected, obtained and the way to reproduce it. An `environment` result is not a pass: say which Scenarios it leaves unverified.
- A defect outside the Scenarios becomes a new item (`create_items`, `derivedFrom` this item, after the operator's yes; on an autopilot item record it as a deviation or a Question instead). It does not enter the verdict and does not hold the pull request.

## Person-led acceptance run

When the pull request's Risk calls for it, a person validates before the merge.

- She picks the Scenarios of the risk; list them with their values and ask which. You run them with her, on the pull request's branch, and you commit nothing.
- Each non-accepted result is triaged with her, with the destinations of `sw-review`: fix (holds the merge), defer (a new item), discard. A `possible_change` is decided with the author.
- You run and report; the human review and the approval stay hers.

## Red flags: stop

- "It works" said from a test and not from a run.
- A Then loosened to match what you saw.
- A Scenario run once, or never with an item in error.
- Anything written in the database, or real personal data used.
- An `environment` result counted as a pass.

## Never

Declare evidence you did not run; edit code or tests; do the human review; use production or real personal data; `apply` infrastructure.
