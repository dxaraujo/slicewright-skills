---
name: sw-setup
description: "Sets up Slicewright in this project, from inside the client - installs the agents, merges the project rule (Claude Code) and the MCP entry, checks the token variable and the contract, picks the Spec format and writes the project's Commands section. Run once per project. Use when the person says \"set up slicewright\", \"install the agents\", \"connect this client\", \"check the connection\", or when another skill stops and names sw-setup."
metadata:
  kitVersion: "6.6.0"
  contractMajor: "6"
---

# Setup

The skills are installed already (by the skills CLI). This skill installs the agents, checks the connection and prepares the repository. The agents are optional: without them `sw-review` and `sw-verify` run in the main context, with no isolation. It does not include the preamble: its first step needs a working `get_context`, which is what step 6 checks.

How to run: one question per message. Detect first, then ask the person to confirm what you found. Report an honest status for each step: `done`, `already there`, `skipped` or `not run`; "not run" is never "ok". Never read or show a credential.

## Steps

1. Detect the client you run in (Claude Code, Codex, Gemini CLI, OpenCode or Kiro) and confirm. The files are in this skill's folder: `assets/agents/<client>/`, `assets/mcp/<client>/` and, for Claude Code, `assets/settings/claude-code/`.
2. Copy each file of `assets/agents/<client>/` to its place (the path inside is relative to the project root). If the target exists with other content, show the difference and ask before replacing it; never overwrite a file a person edited.
3. Claude Code only: the project rule. Show the `permissions.deny` entries of `assets/settings/claude-code/.claude/settings.json` and ask before writing. On yes, merge them into `permissions.deny` of `.claude/settings.json`: create the file if missing, keep every other key and entry, add nothing twice. On no, write nothing and mark the step `skipped`. If the file does not parse as JSON, leave it byte for byte as it is and show the `permissions.deny` snippet to paste. Other clients: `skipped`.
4. Open the client's MCP file. If the `slicewright` entry is missing, merge it in and keep every other entry; if the file cannot be parsed, leave it alone and show the entry to paste. Replace `<origin>` with the server's address (ask). A production address is never accepted as the test URL.
5. Check that `APP_MCP_TOKEN` is set: report "set" or "not set", never its value. Not set: tell the person to export it in the shell the client starts from, and mark step 6 as `not run`.
6. Call `get_context` once. Works and the major of `contractVersion` is 6: say so. Otherwise say which: the token does not work, or the server speaks another contract and the kit tag of its major must be installed.
7. Spec format: look for `openspec/` and `.kiro/specs/` and confirm what you find. If neither exists, ask once which to use and create the folder: run the tool's own init if it is installed, otherwise create the empty folder. If both exist, say so and leave the choice to each item.
8. Add `.slicewright/local/` to `.gitignore`, merging: create the file if missing, keep every line, add nothing twice.
9. Commands: read the "Commands" section of the client's instruction file. If it is missing, ask for the commands one at a time and, after a yes to the text you show, write it there, adding to the file and never replacing what is in it.
10. Print the profile advice: `full` for `sw-develop`, the specifier and `sw-orchestrate` (how far an agent runs alone comes from the item's Autonomy, not from the token), `read_only` for `sw-status`, the researcher, the reviewer, the verifier, the architect and the security reviewer unless they record. Then list each step with its status.

## The project's commands

How to build, test each module, lint, run the app, the test URL, and whether CI exists and how to read it: read them from the "Commands" section of the instruction file of your client (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md` or the Kiro steering files). Never guess a command.

- If the section is missing, ask the person once for: build, test per module, lint, run, test URL, CI. Use the answers for this session.
- After the person's yes, `sw-setup` writes the answers as a short "Commands" section in that file. Only `sw-setup` writes it.
- Nothing about commands is stored in the app.
- A command you did not read there and did not run is not a command you can cite as evidence.
- If the instruction file has the section but a command fails, say so and ask; do not replace it with another one.
- Run a module's tests with its own command, then the full suite once at the end.

## The Spec in the repository

The Brief lives in the app; the Spec lives in the repository, on the item's branch. It traces to the Brief's Rules and Scenario codes and never repeats its status or approvals.

- **Format**: `openspec/` means OpenSpec; `.kiro/specs/` means Kiro. If both exist, ask the person which one this item uses, once. If neither exists, stop and name `sw-setup`, which asks once and creates the folder.
- **Folder**: named by the item, `feature-43` or `bug-234`: `openspec/changes/feature-43/` or `.kiro/specs/feature-43/`.
- **Files by track**:
  - Standard: Kiro `requirements.md`, `design.md`, `tasks.md`; OpenSpec `proposal.md`, `specs/<capability>/spec.md`, `design.md`, `tasks.md`.
  - Fast, a feature: the same in one pass, with no `design.md` review (Kiro) or the decisions closing `proposal.md` and no `design.md` (OpenSpec).
  - Bug: Kiro `bugfix.md`, `design.md`, `tasks.md`; OpenSpec `proposal.md`, a MODIFIED delta, `tasks.md`.
  - Trivial: no folder; everything is in the pull request.
  - A section with nothing to say reads "Not applicable."
- **Criteria**: Kiro, EARS numbered `N.M`, each ending with its Scenario code: `1.1 WHEN <trigger>, THEN the <system> SHALL <visible result> (SC-01)`. OpenSpec: `## ADDED`, `## MODIFIED` (the whole new text) or `## REMOVED Requirements`, each `### Requirement:` with a `#### Scenario: SC-01 <title>` using WHEN and THEN. Every Scenario of the Brief appears once, with its code and values.
- **`tasks.md`**: one task per behaviour, test first, with its done command and Scenario code; the last task is the full suite. Take the next unticked task and tick it in the commit that does it. Rework adds `[R1]`, `[R2]`.
- **Validation**: OpenSpec `openspec validate feature-43 --strict` before asking for approval and before the pull request; fix and run again, never skip.
- **Archive before merge**: when the full suite is green, the last commit is the archive (OpenSpec `openspec archive feature-43 --yes`; Kiro moves nothing). The agent never merges.

## Never

Write, show or ask for the token; overwrite an agent file or a Commands section a person edited; write the project rule without the person's yes or replace a settings file instead of merging into it; accept a production URL as the test URL; call a step ok when it did not run.
