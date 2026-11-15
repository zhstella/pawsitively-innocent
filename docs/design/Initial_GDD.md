# Initial GDD — Pawsitively Innocent!

G1 working proposal, updated 2026-11-15 from the supplied syllabus and the author's November 9 feedback report. Concept targets below are unmeasured. The original Chinese GDD is preserved in `../history/GDD_v0.2_2026-11-14.md`; this document narrows the G1 approval request without deleting the longer vision.

## The X

A playful two-player mystery in which players investigate household incidents, while one may secretly cause mischief and cover their tracks—or both may be innocent and investigating an accident.

The game covers incidents such as missing food, a broken vase, a messy bookshelf or a damaged toy. The missing-fish case is one example/classic case. The first playable still validates only one selected incident template, with deliberate-mischief and accidental-cause variants.

## Player and motivation

For players who enjoy mysteries, finding clues and causing mischief: observing, questioning, explaining, and occasionally bluffing. This audience is a hypothesis, not demonstrated demand. Proposed observable signal: at least four of six investigation attempts connect two independent clues and support an explanation with evidence. This counts attempts, separately from the six-tester agent comparison below. A secretly tasked player tries to hide or alter permitted traces; no saboteur is guaranteed. Ask whether players would voluntarily play another round, and record why.

## Pillars and concept comparison

1. Uncertainty: neither player can assume that sabotage occurred or that the other player received a secret task.
2. Evidence-based deduction: use interactions, puzzle clues and witness observations to explain the incident rather than guess a role.
3. Replayability: vary the cause and permitted actions so a familiar incident can support a different explanation.

Alternatives assessed for this pitch: a fixed detective case is smaller but can be memorized; a pure chase emphasizes movement over explanation; a procedural house offers variety but adds generation and solvability work. The selected proposal keeps a handcrafted layout and changes the causal event. These are current comparisons, not a claim that all alternatives were presented on November 9.

## Response to the November 9 pitch feedback

The author reports that someone asked whether players solve the case through pure deduction or puzzle solving. The author's answer was that deduction, puzzles and item interactions all matter. This is a confirmed design clarification; the speaker's identity and exact wording are not asserted.

Design response: show how the three activities connect. **Interaction** changes an object's state; **an environmental puzzle** reveals or makes a clue interpretable; **deduction** compares it with other evidence to explain the incident. Puzzle completion alone does not identify the culprit, and the witness does not solve the puzzle or announce the answer.

## Core loop

**Act:** move, inspect, use an object, take, damage or disrupt an object, or ask a witness. **Respond:** deterministic game rules update object state, puzzle state, timestamped events, traces, and eligible NPC observations. **Interpret:** compare the revealed clue with a witness answer and a possible alternative explanation. **Next action:** manipulate another object, inspect a second clue, ask a focused follow-up, preserve evidence, or submit a case; this returns to Act.

Proposed first puzzle, not yet approved or implemented: rotate a desk lamp into a marked useful angle to reveal a faint floor trace, then follow its direction to inspect under the sofa. The deterministic clue depends on the actual mischief/accident variant. Compare it with the affected object's state/timing and the witness's authorized observations before explaining what happened. A trace suggests a route, not an identity; hearing a cupboard does not identify an unseen actor. This is one small environmental puzzle, not a separate puzzle campaign. Both dialogue conditions use the same puzzle and evidence.

## Proposed prototype rules

- A five-minute test round, including an initial 60-second action window; these are tunable values.
- Two local human participants; animal appearance does not reveal identity. A facilitator privately assigns a task before play. Public UI, timer, and spawn rules must look equivalent in both configurations.
- Variant M: one player physically causes the selected incident, such as taking food OR damaging an object; only one representative incident template is built for the first playable. Variant A: both investigate a deterministic environmental accident. The latter is required to test whether a player automatically blames the only other human.
- Both can act from time zero. A failed or blocked mischief action remains an attempt; the game never fabricates a completed incident.
- One hide location, one small object-based clue-reveal puzzle, and a read-only discovered-facts notebook. Taking/hiding is the only evidence relocation in scope; cleaning, fabrication, destruction, trading, and item powers remain future ideas. Lamp orientation and trace visibility are explicit puzzle state, not model-generated evidence.
- At the end, investigators independently submit event + responsible actor/accident + two independent supporting facts. In an all-investigator round both can succeed. The saboteur succeeds only after a real completed action and an unsupported or incorrect attribution at the end. A correct evidence-backed attribution defeats the saboteur. An interrupted action is reported as prevented/attempted, not a completed crime.
- Only deterministic rules score the conclusion. A post-round timeline explains the outcome. Ground truth is available to the facilitator, never to the witness model or ordinary player notebook.

These rules are recommendations to adopt or revise before implementation, not previously approved product decisions.

## Agent hypothesis and baseline

One moving NPC witness follows a simple routine, notices nearby events and remembers only what it saw or heard. Its bounded model receives those authorized memories and the current question, then selects observed facts, requests clarification, or says it does not know. The proposed implementation keeps movement and perception in the game rules and uses the model for memory-based replies/statements. Whether unsolicited statements are needed remains OPEN; they must use the same authorized-memory validation. The model cannot choose the culprit, change evidence, or access private roles, unobserved events, or the full world log.

**Hypothesis:** reactive, memory-based NPC replies make investigation more believable and support useful follow-up questions compared with fixed behavior/dialogue using the same events and observations. **What the player loses with the baseline:** flexible responses to unexpected, context-dependent questions. A script can still deliver the required facts and uncertainty. To isolate reply flexibility, the proposed comparison holds the NPC route, perception rules and available memories constant in both conditions; any broader behavior comparison must be reported separately.

**Playtest question:** With equivalent events, memories and difficulty, does the agent feel more believable, and do its replies help players ask a useful follow-up or choose their next investigation step?

Course minimum at G2/G3: observe at least one external player using the core loop and submit the Initial Playtest Log. Project research target, beyond that minimum: six people each play both versions in matched but different cases. Three play agent first; three play script first. Rotate case-to-condition mapping as well as order. Use a facilitator as the second player with a repeatable action schedule to reduce variation; evaluate unscripted human-versus-human play separately. Both versions expose the same puzzle, authorized fact set, visual feedback, question allowance, and time limit. Do not replay the same solved case to the same person. If recruitment falls short, report the smaller sample and leave the six-person threshold unevaluated rather than claim it passed.

Define a useful follow-up as a question that cites a discovered clue or prior witness statement and checks an uncertainty, time, location, or identity; code menu selections by the same rule. Record per-condition counts, evidence-backed conclusion, 1–5 believability and follow-up-usefulness ratings, latency, fallbacks, and displayed unsupported facts. Proposed prediction: at least four of six testers prefer the agent version; record their reasons and investigate any lower deduction performance. Six testers provide formative direction, not statistical proof. If the script performs as well or better, retain it and revise the agent hypothesis.

## Systems and knowledge boundary

```mermaid
flowchart LR
  P[Player input: move / inspect / hide / ask / submit]
  subgraph W[Authoritative game rules — private truth]
    S[World state + timestamped event log]
    N[NPC routine + perception: position / sight / sound / range]
    J[Deterministic conclusion scoring]
    S --> N
    S --> J
  end
  subgraph K[Authorized witness context — no roles or full log]
    M[Observed fact IDs + recent authorized dialogue]
    A[Agent: select fact IDs / clarify / unknown]
    M --> A
  end
  V[Validate schema + fact ownership + allowed response mode]
  R[Canonical fact renderer or scripted fallback]
  F[Feedback: scene / dialogue / discovered facts / verdict]
  P -->|game action| S
  P -->|question| A
  P -->|conclusion| J
  N -->|eligible memories only| M
  A --> V --> R --> F
  S -->|visible state only| F
  J -->|end of round| F
  F -->|informs next action| P
```

For G2 the model returns structured fact IDs and a response mode, not unrestricted factual prose. The renderer writes factual sentences from canonical authorized records. This makes validation inspectable; merely checking that generated prose cites a valid ID would not establish factual accuracy. NPC observation records preserve modality: heard noise does not reveal an unseen actor. Model output cannot directly write world state or the notebook.

## Scope and cuts

Included: a small 2D house (initial graybox proposal: kitchen + living room, subject to simplification), two local participants, one moving NPC witness, one selected mischief action, one small object-based clue-reveal puzzle, deliberate and accidental variants of one selected incident template (missing food OR a damaged object), two-fact conclusion, scripted and agent conditions, logs and replay. Reuse the author's original midterm systems/designs where available; prior code/assets are not yet present in this workspace and must be checked before import.

Excluded through the requested prototype: 2.5D migration, online networking, 2v2/1v2, procedural buildings, multiple autonomous NPCs, additional incident templates, custom character art, crafting, free-form NPC deception, and destructive evidence editing. First cut dialogue variation; then simplify the map. Preserve NPC memory, validation, the baseline comparison, accident control and a solvable evidence path. A single shared display is a test constraint: private task delivery uses the facilitator; independent private inventories/views are outside this request.

## Latency and cost budgets

End-to-end answer target: p95 ≤2.5 seconds from question submit to visible answer. Basis: a five-minute round should not be dominated by waiting; the target is a design allowance, not an observed provider benchmark. At 3 seconds, display the scripted fallback and discard a late answer. Measure transport, model time, validation, and rendering separately; include failed/timed-out calls and fallback rate in the report so fast fallbacks do not hide slow model responses. Check at least 30 standalone queries before the six-person test; treat the small-sample p95 as provisional.

Maximum six model requests TOTAL across both players per five-minute round, including failed requests; no automatic retries. Planning envelope: 500 input + 150 output tokens per request, including instructions, observation records, and bounded recent context. 6 × 650 = 3,900 tokens. At an assumed stress rate of $20 per million combined tokens, estimated maximum is $0.078, leaving $0.022 within a $0.10 session cap. This rate is arithmetic for planning, not a verified vendor tariff. Before selecting a provider, calculate input/output rates separately, include any reasoning or extra billable tokens, preflight the next call against remaining budget, and fall back if rates or usage cannot be bounded. Log actual usage/cost. The largest uncertainties are context size, model selection, response time, and whether input flexibility adds value.

## Six-dimension Risk Profile

| Dimension | Rating | Current evidence / uncertainty | Mitigation and check |
| --- | --- | --- | --- |
| IP / Concept | Medium | Named references exist; asset provenance and title clearance are unverified. | Design references only; use grayboxes until provenance is recorded; no source-game assets/code. |
| Business / Audience | Medium | Mystery/mischief appeal and replay interest are assumed; no demand data supplied. | Recruit intended players; test both causes and record replay interest and reasons. |
| Technology | High | No implementation in this folder; NPC movement, perception, memory and bounded output untested. | One simple route, deterministic observations, fact-ID output, canonical renderer, 3s fallback; test unseen/heard-only events and late answers. |
| Team | High | One student is the known owner; runtime/art/QA coverage unverified. | Student owns decisions; planned AI coding/review/test roles; one witness/two rooms maximum and separate human verification. |
| Genre / Mechanics | High | 1v1 may expose identity or permit guessing; evidence solvability untested. | Required accident control, identical public setup, two independent facts, protected proof path; inspect role-only accusations. |
| Timeline | High | Nov 23 live-call checkpoint, Nov 28 first-playable recording, Nov 30 combined G2/G3 scope lock and Dec 5 Gold recording leave little integration time. | Freeze 2D slice; baseline before agent; calendar the checkpoint and recordings; cut room/variation before adding features. |

High risks share a cause: several untested systems compete for one student's integration time. Mechanics also has an independent risk: the two-person information structure may remain weak even with reliable technology.

## Role coverage, decisions and approval request

The student retains Executive Producer and Creative Director decisions, including scope, aesthetic intent, release approval and budget. Planned AI coverage and handoffs for production, game design, engineering, art, QA/research, release and documentation are named in [Agent Role Coverage](../technical/Agent_Role_Coverage.md). These are planned executable artifacts, not working agents already run or substitutes for external human playtests. The runtime witness is separate. G2/G3 must demonstrate working roles and remaining gaps; G4 records full coverage and an executable extension artifact.

Recorded author decisions: title/taglines, freely chosen animal appearance independent of identity, no universal public investigator-role announcement, and the November 9 clarification that solving uses deduction, puzzles and item interactions. The desk-lamp example, constrained scope, architecture, budgets and test thresholds are AI-assisted recommendations, pending the student's adoption. Keep this distinction in the recorded pitch.

Request **Approve** to build the small 2D-house slice with hidden tasks, sabotage/accident causes, one moving NPC witness, and an agent-versus-script comparison. A **Hold** requires a concrete correction: remove private-role leakage, restore clues that distinguish the causes, or correct unreliable witness statements; rerun the affected reproduction and attach its log before resubmission. Approval does not claim any prototype already exists. See the Initial Project Plan for confirmed gate dates, the Nov 23 checkpoint and first tasks through the combined G2/G3 scope lock.

## Open questions

- Confirmed from supplied syllabus: checkpoint Nov 23; combined G2/G3 review Nov 30 with recording Nov 28; G4 review Dec 7 with Gold recording Dec 5; G5 Dec 14. The reported November 9 feedback is incorporated above.
- OPEN: exact GDF reader URL/Section 5.2 source and Chandler 2.2/2.3 reading; recording cutoff times other than G1; assigned finals slot in Dec 17–23. Do not invent these details.
- Repository: [zhstella/pawsitively-innocent](https://github.com/zhstella/pawsitively-innocent), created for the G1 documentation package. OPEN: engine, prior code/art availability, licenses, model/provider/version, and actual prices.
- OPEN: adopt the proposed five-minute round, scoring, private task delivery, and test thresholds.
- OPEN: after the first test, do accident rounds and evidence requirements prevent automatic accusations? Does freely phrased questioning justify model latency/cost?
