# Initial Project Plan — G1 through release

Updated 2026-11-15 from the supplied syllabus and G1 assignment. This is an individual final project. The student retains Executive Producer and Creative Director authority. All prototype work below is planned, not completed. Times are planned in America/New_York; check LMS course timezone. Non-G1 recording cutoff times were not supplied.

## Confirmed course calendar

| Date, 2026 | Milestone | Required evidence / deliverables |
| --- | --- | --- |
| Before Session 9 (Nov 16 class) | Midterm peer observation | Silent-playtester notes on three assigned midterm recordings; use Week 3 reply form |
| Sun Nov 15, 11:59 p.m. | G1 recording and post | 3–5 minute pitch recording, short deck, repository Initial GDD, Configuration, Initial Project Plan and Initial Risk Register; planned agent-team coverage |
| Mon Nov 16 | G1 Concept review | Live if selected; otherwise recording review |
| By Tue Nov 17 | G1 gate decision | Read Approve/Hold comment on CourseWorks; separate from grade; act on named correction |
| Thu Nov 19, 11:59 p.m. | G1 Braintrust | Two replies to posts with fewer than two replies; actual recording moment, observation before cause |
| Mon Nov 23 | Working-session checkpoint | Deployed model call; isolated session state; forced-timeout fallback, in class or recording |
| By Mon Nov 23 | G1 graded feedback | Record actionable changes and distinguish from gate decision |
| Sat Nov 28 | Combined G2/G3 recording | 3–5 minutes showing first playable and actual agent contribution; confirm exact LMS cutoff |
| Mon Nov 30 | Combined G2 Prototype + G3 Production | First playable; Initial Playtest Log; scope-lock plan; updated GDD/Configuration; updated Risk Register; Braintrust notes on three assigned classmates before gate; working development roles and gaps |
| Sat Dec 5 | G4 Gold recording | 3–5 minutes; Gold build after Alpha, external release test, triage and fix verification; confirm LMS cutoff |
| Mon Dec 7 | G4 Final / Pre-Launch review | Final GDD + Configuration; harness and CI evidence; Gold build; updated Playtest Log; executable extension artifact and full role coverage; three assigned Braintrust notes before gate |
| Mon Dec 14 | G5 Retrospective / Closure + showcase | Final game, AAR and final Playtest Log; peers review draft AAR/showcase evidence; no additional G5 recording; optional System Card Response |
| Dec 17–23 | Finals capstone presentation | Engineering & Design Retrospective, 8–10 minute recorded walkthrough, written appendix and live presentation; exact assigned slot OPEN |
| Dec 23 | Term deadline | All course work due; no extension is assumed |

At least one external player must be observed at G2/G3. Between G2/G3 and G4, test a revised encounter with an external player and link an observation to a change. After Alpha and before the Gold recording, complete an external release playtest, triage and verify fixes. Use at least two distinct external players across G2–G4. Between G4 and G5, play three assigned classmates' builds and collect feedback on this game.

## First tasks through combined G2/G3

These are proposed internal work windows, not extra syllabus deadlines. Move the plan to Asana after G1. The student owns delivery; planned AI roles and artifacts are in Agent_Role_Coverage.md. Estimate capacity at G1; if short, cut dialogue variation and simplify the map, retaining one simple environmental puzzle, NPC memory, baseline, evidence path and knowledge boundary. Reuse the original 2D midterm systems once their availability and provenance are checked.

| ID / target window | Task and planned support | Dependencies | Acceptance evidence |
| --- | --- | --- | --- |
| P0 / Nov 15 | Finish G1 links, adopt/revise proposal, add reported Nov 9 clarification — student | None | Recording 3–5 min; actual repo links; plan, initial risk register and role map included; no fabricated build results |
| P1 / Nov 16–17 | Inspect reusable midterm work; minimal 2D rules, graybox and event log — design + engineering | P0; apply any Hold correction | Reuse/provenance checked or graybox chosen; selected mischief event, blocked attempt and accident replay correctly; both players act from time zero |
| P2 / Nov 18–19 | One clue-reveal puzzle, two-fact conclusion, moving NPC routine/perception and scripted memory-based dialogue — design + engineering + QA | P1 | One short NPC route; only seen/heard events enter memory; manipulating an object changes explicit puzzle state; both variants solvable with two independent reachable facts |
| P3 / Nov 20–22 | First deployed memory-based model reply; fact-ID validation/rendering, session isolation, forced-timeout behavior — engineering + reviewer | P2 | Actual call log with model/config ID; agent and script receive equivalent observations; a second session cannot read the first session's facts; forced 3s timeout falls back once and ignores late answer; no secret-role leakage |
| P4 / Nov 23 checkpoint | Demonstrate call, isolation and forced timeout — student | P3 | In-class demo or recording plus logs; record failures honestly and keep a corrective task if checkpoint is not met |
| P5 / Nov 24–25 | Harness/CI and bounded repeated live trials — engineering + QA | P3 | Deterministic rule/state invariant, valid terminal path, invalid action and an actual observed regression test; passing PR checks required before merge once repository exists; real trials record configuration, failures/unavailable runs, latency and cost |
| P6 / Nov 25–26 | Observe at least one external player and revise encounter — student facilitator + QA analysis | P2, P4 | Consent, anonymous observation before interpretation, build/config IDs, issue → change → verification in Initial Playtest Log |
| P7 / Nov 27 | Freeze G2/G3 recording candidate and prepare scope-lock proposal — producer + reviewer | P5, P6 | Working loop, deployed witness and deterministic fallback; updated docs and risks; working development-agent artifacts and gaps demonstrated; pending features explicitly cut/deferred |
| P8 / Nov 28 | Record first playable, 3–5 min — student | P7 | Actual build shown; honest failures; decisions vs agent contributions; submit by LMS cutoff |
| P9 / Nov 29–30 | Braintrust and combined review/scope lock — student | P8 | Three assigned peer notes before gate; G3 scope lock records accepted features, cuts, owners, acceptance and remaining risks in Asana |

The six-person counterbalanced agent/menu comparison and 30 standalone queries are project research targets, not course minima. Start with the required external-player observation. If the target sample or query count is not reached, report actual counts and leave the proposed thresholds unevaluated. Run bounded repeated live trials before the gate; do not present replay data as current live performance.

## Scope lock through closure

Nov 30 is the scope-lock review, not permission to start 2.5D or online networking. Proposed Dec 1–2 Alpha: implement the accepted encounter revision and rerun deterministic/live checks. Dec 3–4: external release playtest after Alpha, triage and verify fixes, then freeze a reproducible Gold candidate before Dec 5 recording. Dec 7 review records release implementation and full role coverage. Between Dec 7–14: play three assigned builds, collect showcase feedback, complete final game and AAR. Reserve Dec 15–16 for the retrospective and appendix before the assigned finals slot; this is an internal target.

The final archived release needs deployed in-game agents, replay/run instructions, CI evidence and deterministic fallback. AAR sections: Process; Production; Team & Communication; Tech & Tools; Playtesting & QA; Top Three lessons. For the first five, document what went right, wrong and was learned. Retrospective adds causal analysis, at least two research papers or external references, commit/PR authorship appendix from `git shortlog` and `gh pr list --author`, and Asana gate/task export linked to tests/decisions. Prepare those records during production, not from memory at the end.

Hold recovery at any gate: capture the named failure, implement its bounded correction, rerun the reproduction and attach the log. Do not label an untested correction closed. Only the course reviewer issues Approve/Hold.
