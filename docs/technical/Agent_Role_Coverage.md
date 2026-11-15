# Planned Agent Artifacts and Development Role Coverage

G1 plan, 2026-11-15, aligned with the supplied syllabus. All paths below are **planned destinations, not existing executable files**. G1 plans the team; combined G2/G3 demonstrates working roles and gaps; G4 records full coverage. The final is individual: the student retains Executive Producer and Creative Director responsibility. No subagents were executed to create this planning document.

## Common manifest and executable extension

Ship at least one executable agent extension as a tool bundle/platform-equivalent interface. Proposed runtime artifact: `agents/runtime_witness/tool_bundle.py` exposing `answer_question`; manifest: `agents/runtime_witness/manifest.json`. The implementation language/host must be reconciled with the selected engine; these names are proposed, not runnable commands or a locked stack.

Every agent configuration's common manifest retains these fields, either inline or pointing to native files:

| Manifest field | Proposed content / G1 status |
| --- | --- |
| purpose / available_tools / prohibited_actions | Runtime: select authorized facts for a question. Only read authorized observations; no world/role writes, full-log read, verdicts, arbitrary tools or policy changes. Development roles use the allowlists below. |
| memory_policy / named_context_sources | Runtime current round only, keyed by session + witness; sources: `AuthorizedObservationStore`, `CurrentQuestion`, `AuthorizedDialogueWindow`; no cross-session retrieval. Reset on new round. Development roles cite named repo files/diffs. |
| model / settings / configuration_version | Provider/model identifier and exact settings OPEN; record when selected. Proposed config version `g1-plan-2026-11-15`. Do not pretend this is a working model configuration. |
| prompts / system_instructions | Versioned prompt file per role; runtime instruction draft is in Initial_Configuration.md. Pin actual prompt hash/version when implemented. |
| named_failure_modes / evaluation_cases | Cross-session leak; unseen actor disclosure; prompt injection; unknown/stale fact ID; malformed JSON; timeout/late answer; exhausted spend; irrelevant fact selection. Link deterministic and live cases. |
| logging_policy / human_override_points | Anonymous test IDs, model/config/prompt, outcome, actual latency/cost, unavailable/failing runs; never keys. Student can disable model, use baseline, stop spend, reject a handoff or block release. |
| test_command / ci_workflow_path | Exact command OPEN until runtime exists. Proposed paths `tests/agent_harness/` and `.github/workflows/agent-checks.yml`; must be populated and run, not claimed as present. |
| limits / fallback / knowledge_boundary | Six model requests total/round; no automatic retries; 3s fallback; $0.10 planning cap; preflight actual billable token policy. Allowlisted observations only; canonical factual rendering. |

The moving NPC has a simple engine-controlled routine and sight/hearing filter. The runtime model is a proposed memory-based reply/statement component, not a tool that writes world state. Native in-game affordances are `answer`, `clarify`, `unknown`; the deterministic observation store is its only retrieval source. Any reactive statement uses the same validation and budgets. A valid fact ID still needs relevance evaluation against a human-coded question. The baseline uses the same route/events/observations with fixed dialogue so the reply comparison remains interpretable.

## Role map

Each planned development skill is an executable Codex skill artifact once implemented and connected to its stated tools. A path alone is not working-role evidence. At G2/G3, record actual versions, a representative invocation/output, handoff and a checked result for each implemented role; explicitly list uncovered roles.

| Development role / planned executable artifact | Purpose and named context | Tools / permissions | Outputs and handoff | Evaluation / student approval boundary |
| --- | --- | --- | --- | --- |
| Executive Producer + Creative Director — **student; human role, no agent artifact** | Scope, budget, experience, gates; syllabus, GDD, risks and playtest evidence | Final decisions, recruiting with consent, release/submission authority | Approved brief/acceptance → assistants; final gate request | Student owns creative choices, expenditure, cuts and release. No assistant inherits this authority. |
| Production / coordination — `.agents/skills/production/SKILL.md` | Plan dependencies, scope lock and risks; Project Plan, Risk Register, approved GDD | Read approved project files; draft Asana changes; no external writes without human authorization | Task/risk proposals → student → implementation/review | Dates match syllabus; each task has evidence and owner; student approves scope/Asana changes. |
| Game/system/level design — `.agents/skills/game-design/SKILL.md` | Refine loop, one puzzle, scoring/balance; Initial GDD, Nov 9 feedback, anonymous playtest log | Read design/evidence; draft rule/data changes in assigned files | Versioned rule/puzzle spec → engineering and QA | Two-fact valid path and variant consistency; student approves experience/rule changes. |
| Engineering / integration — `.agents/skills/engineering/SKILL.md` | Implement state, runtime bundle, observation filter, rendering; approved spec, config, assigned code | Scoped repo edits and local build/test tools; model/service access only within authorized limits; no merge/deploy authority | Diff + tests/run notes → reviewer, QA and student | Invariants, isolated sessions, invalid-action rejection, bounded failures; student accepts diff and integration. |
| Code/architecture review — `.agents/skills/review/SKILL.md` | Check boundary, contracts, changes and actual failures; PR diff, config, tests, GDD | Read-only repo/diff/log inspection; run approved local checks; no self-merging | Evidence-backed findings → engineer; unresolved findings → student | Reproducible findings; independent requirement check; student resolves tradeoffs/merge. |
| Art / UI / audio provenance — `.agents/skills/art-ui/SKILL.md` | Graybox readability and asset credits; approved visual brief, puzzle spec, provenance register | Scoped local layout/asset metadata drafts; no third-party import/publication without provenance and human approval | Readable states + source/terms register → engineering and student | Distinct interactable/revealed/hidden states; no clue/role leakage; student approves aesthetics and reuse. |
| QA / playtest research — `.agents/skills/qa-research/SKILL.md` | Harness and observation analysis; approved rules/config, anonymous logs, observed regressions | Draft/run bounded deterministic checks; live suite only with explicit trial budget; no recruiting messages or manufactured observations | Reproductions, reports, test cases → engineer; findings/changes → student | Real outcomes, consent, build/config IDs, human-coded experience; student conducts external tests and approves interpretation. |
| Release / build / documentation — `.agents/skills/release-docs/SKILL.md` | Archive runnable release, coverage/config, AAR evidence; accepted build, CI, logs, Asana export | Local packaging and documentation; no external deploy, release, submit or merge without student authorization | Candidate archive/run instructions + evidence index → student | Another person can run/replay; manifest/test commands match shipped files; student approves Gold and submission. |

Chandler's The Game Production Toolbox sections 2.2/2.3 are the assigned roles/handoffs reference. Their contents have not been supplied, so this is a project-specific provisional map to reconcile after reading, not a claim to reproduce that text.

## Harness / change discipline

Deterministic suite covers rule/state invariants, a valid path or terminal outcome, invalid-action rejection, and an actually observed regression once one exists. Run on every PR and require passing checks to merge. Do not invent a regression history. Add bounded repeated live trials; run a small live suite when model, prompts, tools, memory or permissions change, and a fuller suite before gates. Record requested/available/completed/failed runs, model/config versions, latency and cost. Replay is useful for reproduction but cannot establish current live-model performance. Human playtests evaluate experience; if model grading is introduced, validate its rubric against human judgments.
