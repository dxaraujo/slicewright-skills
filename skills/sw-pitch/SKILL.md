---
name: sw-pitch
description: "Shapes a Slicewright Epic into a one-page pitch of six parts - problem, appetite, solution sketch, rabbit holes, out of scope, and the list of Features the bet creates - by interview and research, for Product to bet on. Use when the person says \"pitch this epic\", \"shape the epic\", \"write the pitch\", \"slice the epic\", \"write the PRD\", or an Epic is Accepted and needs a bet."
metadata:
  kitVersion: "9.0.0"
  contractMajor: "9"
---

# Pitch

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

The pitch is the Epic's one text and its one approval is the bet. There is no PRD and no slicing step: the bet creates the Features of the pitch's list, and each Feature gets its own Brief and Spec later (`sw-refine`, `sw-plan`). The pitch lives only in the app; an Epic has no Spec in the repository.

## Steps

Copy this list into your answer and tick it as you go.

- [ ] `get_item` and `get_brief` of the Epic. If it is Accepted, start with `start_shaping` (`complete_transition`).
- [ ] `record_task` start. Research the area the Epic touches (`_research`) and interview the person (`_interview`) until the six parts are clear. Each research source becomes a reference link of the Epic (`update_item_state` `reference`); the findings go into the pitch (the sketch, the rabbit holes).
- [ ] Write the six parts with `update_brief` `set_text` (`pitch.*`), one page in all. A part a person wrote gets yours as a proposal, never an overwrite.
- [ ] Cut the list of Features (below) and write it as `pitch.features`.
- [ ] `record_task` finish. Tell the person the pitch waits for their bet.

## The six parts

- Problem (`pitch.problem`): who suffers, when, and what they do today. One short paragraph with a real case.
- Appetite (`pitch.appetite`): the investment limit in weeks. It is a ceiling the team accepts, not an estimate of the work.
- Solution sketch (`pitch.sketch`): the main elements and how they fit, rough enough to leave room, concrete enough to bet on. No file paths, no design.
- Rabbit holes (`pitch.rabbit_holes`): what could swallow the time, and what the team does about each one.
- Out of scope (`pitch.out_of_scope`): what a reader might expect and will not get. Required: the bet waits for it.
- Features (`pitch.features`): the list the bet creates, one Feature per line, in the order they are delivered. Required: at least one.

## The list's shape

- Every line is `- <title>`, a title of 1 to 300 characters; at most 50 lines; blank lines are ignored.
- Any other line is refused with `pitch.features_invalid`, naming the line: fix that line and write the list again.
- The titles become the Features as they are written: no size, no Brief, in Accepted, children of the Epic.

## How to cut

- Vertical, from the entry, through the rule and the data, to the output the person sees: API and web together. Never by technical layer, never by role or team.
- The first Feature is the thinnest that proves the whole path end to end (a tracer bullet): one simple case through every layer. The others thicken it with more rules, cases and exceptions.
- Each Feature is verifiable alone and fits in size L. If one is larger, cut it again.
- A Feature is not so thin that nothing can be shown when it ends; one with no visible result is part of another.
- Name each Feature for what the person gets, in the pitch's words.
- Order the rest so that each one builds on the ones before it.
- Show the list to the person before you write it, with two lines on why the first one is the tracer bullet.

## After the bet

- The bet is Product's decision on the Epic's page (recorded by a person). It moves the Epic to Delivering and creates the Features at once. You never move it and never record it yourself. Read the status with `get_item` later.
- After the bet the pitch stays as it was bet on: `set_text` is refused.
- A Feature found later is added with `add_features`, only after the person's yes in this session. The person behind the token must be Admin or Product.
  - Two phases: `start_transition`, then `complete_transition`, each with the same `input.items` (one `{ type: "feature", title }` each).
  - An agent's `add_features` answers `pending_confirmation`: a person confirms it on the web, and only then are the Features created. Stop, tell them, and do not repeat the call.
- The Epic completes by itself when all its Features are closed and one is Done.

## Rules

- A rule or a number without a source stays a Question in the Brief, with your recommendation.
- An Epic whose whole list fits in one Feature of size L is a Feature: say so; Product may turn it into one on the Epic's page.
- Never write a Feature's Rules or Scenarios into the pitch: they belong to the Feature's own Brief.

## Red flags: stop

- A Feature named for a layer ("the database", "the screen").
- A first Feature that proves only a part of the path.
- A Feature bigger than L.
- Features added before the person said yes.

## The interview

Build a decision tree of the touched area only, in this order, so that an answer above changes the questions below: scope, actors, behaviour, exceptions, data, integrations, non-functional, out of scope.

- A fact that has a source is found by research, never asked of the person.
- Ask only the frontier: at most 5 questions per round, numbered, each with your recommendation and its reason, so that "yes" accepts all of them.
- A vague answer means the recommendation stands, attributed to the person. An answer by number leaves the other questions open.
- A message that does not answer the question confirms nothing. "Yes" to "A or B" chooses neither; "either one" is an answer, and the recommendation stands. The recommendation holds only when the yes covers all of them.
- "Enough" sends what remains to Questions in the Brief.
- With no person in the session, ask nothing: write Questions.

## Research before planning

Read the code before you write anything about it. Facts only: no plan, no opinion.

1. Write 3 to 7 questions you need answered before opening the code.
2. Then read, in this order: the structure of the area; the current flow; one or two analogues read end to end with their tests; what can be reused; the data; the tests; the documentation.
3. Every fact has `file:line`. What you looked for and did not find goes in a section "Not found".
4. A fact that has a source is found, never asked of the person.
5. Keep the notes to about 150 lines, in the progress log (`log_progress` resume), not in a new file. List each source with a title and a URL or a path in the repository: the skill records it as a reference link of the item (`update_item_state` `reference`). The findings go where they are used: Questions and Rules in refinement, the pitch of an Epic, `design.md` at plan time.
6. Stop when the questions are answered; do not read the whole repository.
7. Say where a fact is uncertain instead of filling the gap.

## Never

Place the bet; invent a fact (a Question instead); write the appetite as an estimate; add Features without the person's yes.
