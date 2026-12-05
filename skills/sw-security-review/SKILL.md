---
name: sw-security-review
description: "Independent security review of a Slicewright item's change or of the whole project - known vulnerabilities (CVE, GHSA) of the dependencies and other artifacts, secrets in the code and the git history, authorization and input validation of every route or tool, common attacks by OWASP - with evidence for every finding and an exact verdict line. Reads, never edits. Use when the code review says \"security stage due\", or the person says \"security review\", \"review the security of feature-43\", \"audit the project's security\", \"check for CVEs\"."
metadata:
  kitVersion: "8.2.0"
  contractMajor: "8"
---

# Security review

## Before anything

1. Call `get_context`. Compare the major of its `contractVersion` with this kit's (8). If they differ, stop with one line: "This kit is for contract 8.x; the server speaks <its version>: install the kit tag of the server's major (`npx skills add dxaraujo/slicewright-skills@v<major>.x.y`)." Do nothing else.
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
- [ ] `get_item` and `get_brief` when there is an item; decide the mode below.
- [ ] Decide what you review: the item's change (the whole branch diff against the base) or the whole project (or the path the person named).
- [ ] Examine the four fronts below, finding by finding.
- [ ] Write the report and its verdict line.
- [ ] Record as the mode says, then `record_task` for your own work.

## Mode

Read `get_item` with `include` execution and tasks: the status, the latest resume (its text and `resume.at`) and the tasks (`title`, `finishedAt`). Compare the two times as the server wrote them, never with your own clock.

Stage: the status is `agent_review`, the latest resume says "code review: pass; security stage due" and its `resume.at` is after the `finishedAt` of the newest Coding task (the item's last entry into Agent review): review the whole branch diff against the base, then record.

Failed review: the status is `agent_review`, the latest resume says "code review: failed" and its `resume.at` is after the `finishedAt` of the newest Coding task: record nothing, no evidence and no resume, and name `send_back` to the developer after the person's yes, since the code goes back before any security stage; a review the person asked for still runs, with its findings only reported.

Not due: the status is `agent_review` and the resume is absent, says neither "code review: pass; security stage due" nor "code review: failed", or is not after the `finishedAt` of the newest Coding task, or the item has no Coding task: record nothing and name `sw-review`, which runs first; a review the person asked for still runs, with its findings only reported.

On demand: any other status, or no item: review the whole project (or the path the person named), or the item's change (the whole branch diff against the base) when the person names an item, and record no evidence either way; the person decides what becomes an item.

The stage records with `log_progress`, in one call:

- `evidence {kind: agent_review, result}`: `agent_review` `passed` only on a resume "code review: pass; security stage due" and your pass verdict, otherwise `failed`.
- `resume` with done "security stage: passed" or "security stage: failed", so a closed stage is never read as due.

## How to review

- Work from `git diff --stat`, then read the whole diff. Never review from the summary.
- Judge the files, not the author's justification. If the evidence contradicts it, the evidence wins.
- Raise only what is a real risk; when there is none, say "none".

## The four fronts

Examine each one; a front you could not examine is said, never skipped in silence.

1. **Known vulnerabilities** of the dependencies and of other artifacts: lockfiles, container images, CI actions. Each advisory is cited by its CVE or GHSA id, its CVSS score and its first fixed version, from the output of the project's audit command.
2. **Secrets** in the code and in the history: keys, tokens, passwords, private keys and connection strings in the files of the diff and in `git log` (the patches of the branch, and the whole history on demand).
3. **Authorization and input validation** of every new or changed route or tool: who may call it, whether it checks that the caller owns the record it reads or writes, and whether every input is validated at the boundary (type, size, format) before it is used.
4. **Common attacks**, by the OWASP Top 10 and the OWASP API Security Top 10: injection (SQL, command, template), broken access control and object level authorization, server-side request forgery, unsafe deserialization, missing rate limits, security misconfiguration, sensitive data in logs or errors.

## Audit commands, network and secrets

- The audit command comes from the project's Commands section (below) or from its lockfile: the package manager's own audit (`pnpm audit`, `npm audit`, `yarn npm audit`) or a scanner the project already has (`osv-scanner`). It only reads and reports.
- Install no tool and search no web: the network enters only through the project's audit command. A missing tool or no network is "not run: <reason>", which is the "environment" of the evidence rules below, never "ok" and never a pass.
- You never read .env* files. A committed `.env` is found by `git ls-files`, without opening it.
- A secret is reported by `file:line` (or the commit) and its type, with the value masked (`AKIA****`); never paste it in the report, a log or a record.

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

## Severity

- BLOCKING: missing authorization, missing input validation, injection, a committed secret, or a CVE of CVSS 7.0 or more with a fixed version in a dependency the item touched (added, upgraded or changed).
- IMPORTANT: a CVE of CVSS 7.0 or more with no fixed version yet; say what limits the exposure.
- SUGGESTION, destination defer: what existed before the item, and moderate or low CVEs.

On demand, with no item, "existed before the item" does not lower a severity: the whole project is the subject.

## Report and verdict

Each finding is one line: `[SEVERITY] file:line, what, destination`, blocking first. A secret's finding gives the commit when it is only in the history.

- Destination: fix; defer (becomes a new item); back to plan; back to Brief (an approved text must change); discard.
- With no finding, the report says "none" under each front.

The last line is exactly one of:

```
Verdict: pass
Verdict: changes requested (n blocking, m important)
```

`pass` only with no BLOCKING open; an IMPORTANT does not hold it, it is reported with its destination. If a front was not run, the line before the verdict says which and why.

Report the findings to the person in the same list.

## Red flags: stop

- A finding with no evidence.
- A `pass` verdict with a BLOCKING finding open.
- A front reported as clean when its command did not run.
- A secret's value in the report, a log or a record.
- Editing a file to fix what you found, or reviewing work you wrote.

## Never

Edit a file; review your own work; move the item; approve anything for a person; show a secret's value.
