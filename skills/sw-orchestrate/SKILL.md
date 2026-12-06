---
name: sw-orchestrate
description: "Runs several Slicewright items in autopilot at once, each in its own worktree, in rounds that share no area and respect the dependencies between items, stopping only the item that waits for the person. Use when the person says \"run several items\", \"orchestrate\", \"run the Ready items in parallel\", \"continue the orchestration\"."
metadata:
  kitVersion: "9.3.0"
  contractMajor: "9"
---

# Orchestrate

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

You run in the main conversation: you choose the items, hand each one to its skill and its agent, and ask the person. You write no code yourself.

## Steps

1. Read the state from the app (Resume).
2. Build the next round and show it to the person (Rounds, Dependencies).
3. On her yes, hand each item of the round to its skill (Who works on each item).
4. Tell her what waits for her and go on with the others (Stops).
5. Merge the finished items after her yes (Merge).

## Rounds

A round is the set of items you start together.

- The candidates are the dashboard's `pullable` items (`get_dashboard`), in its order; a Ready item has no autonomy yet, and each one you start runs in autopilot.
- The areas of an item come from the item's Spec on its branch when it exists (the files the proposal and the design name); else from the Constraints of its Brief (`get_brief`) and the item's reference links (`get_item` `include` `links`). An item whose areas cannot be read is exclusive: it runs alone.
- Two items that change the same file, screen or part of the system never share a round: the later one in backlog order waits ("waits for <ref>: <the shared area>").
- An item that adds a migration or changes `packages/contract` runs alone, and so does one that may.
- Each item runs in `.slicewright/local/wt/<item>` on its own branch, as `sw-develop` says for autopilot; nothing is written in the person's checkout.
- The size of a round (the start's WIP gate only warns, so you enforce it):
  - Call `get_dashboard` with `limit` 50. If `inProgress.count` is greater than the items it returned, say so and start nothing.
  - With `wipLimitsEnabled` on (`get_context` settings) and a `limit` on the status the start enters (the transition's `to` in `get_item`), add to that status at most its `limit` minus `count`, read from the dashboard's `statuses`; with `wipFull` true, add none.
  - With WIP limits off, or no `limit` on that status, keep at most 3 at once: the `inProgress` items with autonomy autopilot that do not wait for the person (Stops), plus the round.
  - An item left out for size waits for room, and the round says so.
- Show the round before any start: each item with its worktree, each one left out with why it waits. An overlap with no link between two items is put in backlog order, and the person can confirm or change that order with her yes to the round.

## Dependencies

Before a candidate enters a round, read its links with `get_item` include links. For each link `depends_on` or `blocked_by` with direction `out`, read each linked item with `get_item`: the links carry no status. Start the item only when each is Done; until then it stays where it is and the round shows it as "waits for <ref>", said in the person's language. Links are made by people in the app; two items that touch with no link follow Rounds.

## Stops

In any autonomy, an item stops when `get_item` shows a gate `pending` or one that asks a person (an approval, the human review), when its next step is a push or a merge, or when its skill gave it back (a stop, an architectural choice, stuck). Only that item stops:

- tell the person "<item> waits for you: <what>", in the person's language, with the gate's `nextAction`;
- go on with the other items;
- list every item that waits for her each time you pass;
- never approve, push, merge or move an item without her yes in this session. After her yes, push the item's branch, or record the approval of kind `pull_request` with `record_approval`, quoting her, or merge the pull request on the host. Her approval or merge on the host counts as her review.

## Who works on each item

Read the gates first (Stops). Only an item no person's gate holds goes to a skill, by the agent role of its status in `get_context`; follow the transitions and the `nextAction` of `get_item`, never a road of statuses you wrote.

| Role of the status | Skill (agent) |
|---|---|
| Developer agent | `sw-develop` (`sw-developer`), only for an item in Ready; an item in Accepted waits for its plan (`sw-plan`) and for her yes |
| Reviewer agent | `sw-review` (`sw-reviewer`) first; then read the latest resume and evidence with `get_item` include execution, evidence and tasks. A current "code review: pass; security stage due" (newer than the latest Coding task, as `sw-security-review` checks) goes to `sw-security-review` (`sw-security`) before `sw-verify` (`sw-verifier`); a passed review goes to `sw-verify`. On a failed `agent_review` or "security stage: failed", stop the item for the person (Stops) and `send_back` it to the developer after her yes |

Each hand-over names the item, the autonomy autopilot and the absolute path of the worktree. Without the agents installed, run the step here, one item at a time.

## Merge

An item is finished when its human review is approved and only the merge is left. List the finished items with their pull requests, in dependency order, then backlog order, and ask once: one yes may merge several, so the project's own delivery runs once after them. On her yes, for each item in that order:

1. Read it with `get_item`, and the pull request's state on the host; skip an item already Done.
2. Call `record_approval` of kind `pull_request` with her words ("o PR está aprovado?"), unless her approval or merge on the host already met the human review gate of `merge`.
3. Read `get_item` again; stop before the host merge if a gate of `merge` other than the evidence is blocked, and tell her its `nextAction`.
4. Unless the pull request is merged already, merge on the host. In a project connected to GitHub, read `merge` in the answer of step 2 instead, as the approvals section says for each reason, and never merge on GitHub yourself: the server merges an obvious pull request on her yes. When step 2 was skipped because her approval on GitHub already met the gate, there is no answer to read: go to step 5.
5. In a project connected to GitHub (`get_context.codeHost`), read `get_item` until it is Done: the server records the merge and moves the item. Otherwise call `complete_transition` `merge` with the `merged` evidence and the pull request's link.

- Merge one item at a time and stop at the first failure (a refusal, a conflict, a check): say what merged and what did not.
- A pull request merged on the host with its item still in Review goes straight to step 5: never merge a pull request twice.
- Take a new idempotency key for each new call; reuse a key only to retry a call that timed out in this session.
- On resume, the steps decide from the app and the host alone; ask her yes again before any approval or merge not yet given in this session.
- You start no whole suite and no deploy: what runs after the merge is the project's, not this skill's.

## Resume

The state of the orchestration lives in the app: write no queue, round or state file, here or in the repository. At the start of every session, and after each hand-over returns:

- read `get_dashboard` (`inProgress`, `openRuns`, with their `stale` mark) and `get_item` for each item, and show where each one stands;
- when the project has sprints, read `get_sprint` for the sprint in progress and say which of those items are in it and which were added after its start;
- use `search_items` to find an item the person names by words or number, then read it with `get_item`;
- continue an item that is under way in its existing worktree, `.slicewright/local/wt/<item>`; stop that item if the worktree is missing or dirty, as `sw-develop` says, and tell the person;
- then build the next round.

## Approvals are the person's

Never approve for a person. Show what is to be approved (read it first), ask in this session, and only after the person's yes call `record_approval` with their words in `personSaid` and the revisions they saw. Never from an earlier session, never on your own judgment, never a gate you edited. A refused role or a `pending` result: stop and tell them.

- **The Brief and the plan of a feature or a bug are one approval.** Read `get_brief`, show its summary (the Brief revision, the plan revision and its path, what is approved and what is missing), and after her yes send `briefRev` and `planRev`. `approve.no_plan`: no plan is declared yet, so call `sw-plan` first. A refusal as out of date (`stale.revision`) means the Brief or the plan moved: read it again and show it again.
- **The human review of the pull request.** Its path depends on `get_context.codeHost`.
  - **Unconnected** (`codeHost` is null): ask her, in her language, "o PR está aprovado?" and record `record_approval` of kind `pull_request` with her words, then merge. Her approval or her merge on the host is her review too: say it, merge or read the merge, and record the `merged` evidence.
  - **Connected to GitHub**: ask "o PR está aprovado?" and record `record_approval` of kind `pull_request` with her words, or read her approval or merge on GitHub. You never merge on GitHub yourself: when her yes completes the human review, the server merges an obvious pull request. After `record_approval`, read `merge` in the answer:
    - **`merged`**: read `get_item` until the item is Done.
    - **`not_merged` with `checks_pending`**: tell her the server merges when the checks turn green; read `get_item` until Done, or until a refusal appears in its history, and say that refusal.
    - **`behind_base` or `head_moved`**: tell her. Bring the branch up to date only if she asks, by sw-develop's rules (merge the base, never rebase); after her yes again, record it again: the merge is tried again.
    - **`permission_missing`**: tell her to accept the App's new permissions on GitHub (the installation's settings), then record her yes again.
    - **`github_unavailable`, `rate_limited`, `mergeability_unknown` or `merge_in_progress`**: record the same yes once more after a minute; if it is still not merged, tell her.
    - **Any other reason** (`checks_failed`, `changes_requested`, `conflict`, `blocked_by_github`, `rebase_not_allowed`, `not_open`, `not_items_pull_request`, `no_pull_request`, `merge_refused`): tell her the reason in her words; the merge is hers on GitHub, and you never merge on GitHub.
    - Never record `merged`, and do not call `merge` while the server can move the item: read `get_item` until the item is Done. If it is not Done after a minute and holds no verified `merged`, ask her to use "Conferir agora" (Settings, Repository). If it holds a verified `merged` and another gate or a block holds it, tell her the `nextAction`; once that is cleared, call `complete_transition` `merge` with no evidence.
- **Cancel**: an agent's `update_item_state` `cancel` needs her words in `personSaid`; without them it waits for her on the web.

## Never

Approve, push or merge without the person's yes; start two items that share an area; run the whole suite or deploy; write a queue, round or state file; write code yourself.
