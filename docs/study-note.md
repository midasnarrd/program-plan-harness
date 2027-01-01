# Harness study note: the architect's development pipeline

Date: 30 Dec 2026
Based on: CLAUDE.md and the eight agent files, each read in full.

## What it is

Eight agents working as a software delivery team:

planner -> plan-reviewer -> [architect] -> developer -> senior-developer -> traceability -> functional-tester -> perf-tester

Each one does a single job, leaves a result, and the next one checks that result before starting.

## Top three problems

1. **Results don't get saved.** Four agents can't write the file they must produce or update, and three reports have no saved home. The gates read those files, so they have nothing to check. (Findings 1, 2)
2. **The files disagree on the rules.** They differ on the agent order, on whether steps can be skipped, and on whether code review blocks testing. (Findings 5, 6, 7)
3. **Guesses can pass as facts.** The original request isn't recorded, requirements have no source, and the planner's own targets aren't labelled. (Findings 8, 9, 10)

## All findings and fixes

### A. Stops the pipeline from working

| # | Finding | Where | Fix |
|---|---|---|---|
| 1 | planner, architect and traceability must save a file but have no Write. plan-reviewer must update the plan's status but has no Edit | Tool lists | Add Write to the three, Edit to plan-reviewer |
| 2 | Three reports are never saved: developer, functional test and code review. The code review isn't in CLAUDE.md's list at all, and senior-developer has no Write | developer, functional-tester, senior-developer, CLAUDE.md | Give each a file path; add Write to senior-developer |
| 3 | The ADR has a Status line (DRAFT) and a separate Decision line. Nobody is told to change the Status, and developer.md doesn't say which one it checks | architect, developer | Use one status line |
| 4 | A corrected plan can get stuck: the reviewer accepts only DRAFT, but nobody sets REVISION REQUIRED back to DRAFT | plan-reviewer, planner | Planner resets it after fixing |
| 5 | Agent order conflicts. CLAUDE.md and plan-reviewer put plan approval first; planner lists architect first; architect accepts a DRAFT plan | Four files | Pick one order, state it once in CLAUDE.md |
| 6 | Code review rule conflicts. traceability needs the review approved, or your go-ahead; CLAUDE.md and developer.md need only a passing build | Three files | Keep traceability's rule everywhere |
| 7 | "Skipping steps is not allowed" and "not required to run the full pipeline" are both stated | CLAUDE.md | Pick one, or define a short path for small work |

### B. Lets the wrong thing through

| # | Finding | Where | Fix |
|---|---|---|---|
| 8 | The reviewer must compare the plan with the user's request, but the plan never records it | planner, plan-reviewer | Copy the request into the plan word for word |
| 9 | Requirements have IDs but no source | planner | Add a source to each |
| 10 | The planner adds performance and security needs from its own assessment, unlabelled. They later become pass/fail targets | planner, perf-tester | Label them ASSUMPTION until confirmed |
| 11 | "Architect Review Required" isn't in the plan template and the reviewer doesn't check it, so the design review can be skipped unnoticed | planner, plan-reviewer | Add a YES/NO line to the template and the checklist |
| 12 | If the architect says APPROVED, nobody else checks the design. Some ADRs go to plan-reviewer, which has no instructions for them | architect, plan-reviewer | Name who approves the design |
| 13 | A missing non-functional requirement doesn't block. The matrix can say COVERED and pass the gap to perf-tester, which measures only speed and memory. A missing security need could slip through | traceability, perf-tester | Block on missing security needs too |
| 14 | The code reviewer starts from the developer's own list of changed files | senior-developer | Build the list independently |
| 15 | On a normal run no person approves anything. You come in only when something goes wrong | All | Add one human approval, on the plan |
| 16 | Gates are written instructions. Example: functional-tester must not touch production code but has the tools to do it | All | Enforce the most important gate with a script or hook |

### C. Smaller

| # | Finding | Where | Fix |
|---|---|---|---|
| 17 | The matrix marks tests TEST PENDING, and nobody updates it after testing | traceability, functional-tester | Re-run traceability after tests |
| 18 | "All tests must pass before done" conflicts with a report that allows FAIL | functional-tester | Say: report FAIL and stop |
| 19 | Every PASS resets the performance baseline, so slow drift is hidden | perf-tester | Also keep a fixed original baseline |
| 20 | At least 1,000 runs per scenario conflicts with a "single request, cold start" scenario | perf-tester | Exempt cold start, or repeat it in fresh starts |
| 21 | Delays are simulated, so a PASS doesn't prove real-world speed | perf-tester | Say so in the report |

## The tricks worth keeping

1. **One job per agent.** The maker never approves its own work.
2. **Hand over by file.** If it isn't saved, the next step can't use it.
3. **Check before starting.** Say exactly what is missing, and stop.
4. **Don't guess, don't stretch.** List the gap instead of filling it.
5. **The checker checks for itself.** It goes to the source, not the maker's summary.
6. **Judge item by item.** Each item gets PASS or FAIL with a reason and what goes wrong if it isn't fixed.
7. **Trace by ID.** Every item can be followed back to its source and forward to its result.
8. **Limit the loop.** One retry, then a person decides.

## What this means for the Recon plan harness

| Piece | Rule taken from this study |
|---|---|
| Planner | Has Write. Every story has a source or is marked ASSUMPTION. Dates stay TBD until confirmed |
| Checker | Reads the inputs itself, builds its own list, saves its own report, never edits the plan |
| Status | One line, one owner per change: planner sets DRAFT, a checker PASS makes it CHECKED, only the program lead sets APPROVED |
| Retry | One fix, then it goes to the program lead |
| Rules | Written once, in CLAUDE.md. Agent files don't repeat them |

## Outside readings (in this order)

### 1. Start here: Harness engineering for coding agent users
Birgitta Böckeler, martinfowler.com, April 2026
https://martinfowler.com/articles/harness-engineering.html

- **Gives you:** the vocabulary. "Guides" steer the agent before it works; "sensors" check it afterwards. You need both.
- **In our setup:** planner.md, CLAUDE.md and the template are guides. The checker is a sensor.
- **Look for:** the difference between checks done by a script (cheap, same answer every time) and checks done by AI (able to judge, less predictable).

### 2. The closest to what we're building: Harness design for long-running application development
Prithvi Rajasekaran, Anthropic
https://anthropic.com/engineering/harness-design-long-running-apps

- **Gives you:** a real planner, maker and checker setup, including what went wrong.
- **In our setup:** a separate checker is not strict by default. The author had to read its reports and correct its prompt over several rounds.
- **Look for:** the cost. One full harness run cost over 20 times a single-agent run, with a much better result.

### 3. The working habits: Agent Harness Engineering
Addy Osmani, April 2026
https://addyosmani.com/blog/agent-harness-engineering/

- **Gives you:** how to grow a harness. Add a rule after a real failure, keep the rule file short, and remove parts that are no longer needed.
- **In our setup:** this is step 3 of the roadmap.
- **Look for:** prompts versus hooks. A prompt asks; a hook enforces.

### Where they differ
Osmani adds rules only after a real failure. Böckeler wants guides and checks working together. Our approach: start with the few rules the architect's files already showed we need, then add more only after a failure.

### What the readings change in our plan
1. **Test the checker before trusting it.** Put three deliberate mistakes in a copy of the plan (a false source, an invented date, a missing requirement). If it misses any, fix the checker first.
2. **Write down what "done" means before the run.** It goes in project.md.
3. **Keep CLAUDE.md short.**

## Agreed roadmap

1. Study (this note)
2. Smallest version: the Recon program plan, with one planner, one checker, saved files and your approval
3. Grow: add a piece only when something goes wrong without it
4. Reuse: turn what worked into a template

Parked for step 3: a script that blocks a plan with missing sources or labels; showing what changed when the specs change.

## Checker test (30 Dec 2026)

Made-up library fines project. No company data.

| Test | Result |
|---|---|
| Plan with three planted mistakes | FAIL, 3 of 3 caught, all as BLOCKER: missing requirement, false source, invented date |
| Same plan, untouched | PASS, no false blockers, 5 minor comments |

The planner also found the contradiction hidden in the inputs, and the requirements that had no ID.

**Tested on the first version only.** The later changes (epics, stronger risks and dependencies, order of work) have not been tested.

**Limits:** three short input files, 20 requirements, one run each. It does not prove the checker holds up on long specs. The missing requirement also left a gap in the numbering, which made it a little easier to find.

## How to run it

1. Put the input files in `projects/recon/inputs/` and fill in `project.md`.
2. Open Claude Code in the `program-plan-harness` folder.
3. Type: `Build the plan for projects/recon`
4. When it stops, check the requirements list against the specs.
5. Type `continue`.
6. Read the plan and `check-report.md`. Only you set APPROVED.

## Current plan layout

- **Milestones** (when): Requirements and Design, Development and QA, UAT and Production Rollout
- **Epics** (what): blocks of features, plus one "Delivery and Rollout" epic
- **Stories**: under one epic, due in one milestone, with "Done when" for user stories
- **Dependencies**: hard or soft, inside or outside the team, and what happens if late
- **Order of work**: the longest chain, where it is stuck, and what can start now
- **Risks**: "If..., then...", with an early sign and an action
- **Gaps**: who can answer, and what each one blocks

Not included yet: tasks (added by the teams in GitLab), effort (Engineering and QA), dates (after the full PRD and charter).

## Open-source skills reviewed (30 Dec 2026)

None adopted whole. Ideas borrowed:

| From | Idea | Where it went |
|---|---|---|
| create-plans | Don't overload the AI in one step | Planner reads the specs once, then works from the saved plan |
| taskmanager | Hard and soft dependencies | Section 5 |
| pre-mortem | Imagine it failed, ask why | Planner, risks step |
| project-planner, taskmanager | Testable criteria for each story | "Done when" |

Rejected: Dwsy and silvainfm project-planner (the same skill; it invents targets, some of its tracing points to requirements that don't exist, and it has no risk section). planning-with-files runs its own scripts at almost every step.

Parked: our own script to check IDs (step 3); turning gaps into workshop questions with recommended answers (after the first plan).

## What was and wasn't checked

- **Outside readings:** read through a tool that returns a summary of each page, not word for word.

- **Checked:** all nine files, against each other and against the CLI's eight points.
- **Not checked:** nothing was run, so these findings come from reading. No settings.json or hooks were shared; if they exist, finding 16 may change.
- **Still weak:** the Recon rules are untested until a first run on the real specs.
