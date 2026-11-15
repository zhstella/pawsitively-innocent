# Pawsitively Innocent! — G1 Speaker Script (Revised)

### My game is called Pawsitively Innocent!.

### Slide 1 — The X

The X is a playful two-player mystery game where one player may secretly cause mischief while the other investigates what happened. While sometimes, both players are investigators and innocent, and the incident is simply an accident. In either case, the goal is to uncover clues and figure out what really happened.



### Slide 2 — Player and Motivation

It's for players who enjoy solving mysteries or secretly causing a little mischief. Players investigate incidents, uncover clues, and piece together what happened. In some rounds, one player receives a secret sabotage mission and tries to cover their tracks.

In playtests, I want investigators to connect multiple clues and support their conclusions with evidence, rather than simply blaming the other player. My goal is for at least four out of six investigation attempts to meet that standard.

### Slide 3 — Core Loop

Say you find a broken vase. You turn a lamp to reveal a mark, then ask a witness what they heard. You compare their statement with the physical clues and decide where to look next.

That's act, respond, interpret, next action: deduction, small puzzles, and item interaction working together.

### Slide 4 — Pillars

My three pillars are uncertainty, evidence-based deduction, and replayability.

Players don't know whether the other person has a secret objective, and every action can leave clues. Investigators must follow evidence to uncover the truth, while each round can unfold differently.

I considered a fixed mystery and a simple chase, but chose this approach because it combines meaningful investigation with unpredictable player interactions.

### Slide 5 — References and Attribution

Goose Goose Duck inspired the idea of secret objectives. Unheard shows how conversations connect events across rooms and time. Shadows of Doubt shows how separate clues build a case.

I'm adapting these ideas without directly using art, dialogue, audio, or code from those games. I'll also build on my own midterm project.

### Slide 6 — Systems Diagram

The game may secretly assign one player a sabotage objective, or leave both players investigating.

It records important actions, including who did what, where, and when. However, an NPC only remembers what it actually saw or heard, not the full truth.

When a player asks a question, the AI agent uses that limited memory to respond. A validator checks the answer against known facts, while the game system determines the actual outcome.

### Slide 7 — Agent Hypothesis

My AI agent is an NPC animal that moves around the house, reacts to events, and remembers what it has seen or heard. It uses those memories to answer questions and make statements.

My hypothesis is that this makes investigations feel more natural and engaging.

I'll compare it with a scripted NPC using the same events. Six testers will try both versions to see which feels more believable and useful. Without the agent, players lose the flexibility to ask unexpected follow-up questions.

### Slide 8 — Scope

For the first playable, I'll focus on two local players in a small 2D house, one puzzle, and one moving NPC witness.

I'll test one incident with two possible causes: player sabotage or an accident. I'll build on my midterm project to keep the scope manageable.

No 2.5D, online multiplayer, or generated maps yet. If needed, I'll cut dialogue variety first, then simplify the map.

### Slide 9 — Budgets

For a five-minute round, my target is to keep 95% of AI responses under 2.5 seconds. After three seconds, the game will use a scripted fallback.

I estimate six AI calls per session, with about 650 tokens each. At an assumed $20 per million tokens, that's roughly eight cents per session, with a ten-cent cap.

These are planning estimates, not measured results.

### Slide 10 — Risk Profile

IP and concept risk is medium because asset sources still need checking. Audience risk is medium because player interest hasn't been tested.

Technology, team, mechanics, and timeline risks are high. The AI could invent witness statements, so I'll validate its answers and use a scripted fallback.

As a solo developer, I'll reuse my 2D project and cut nonessential features if needed.

The biggest gameplay risk is that players simply blame each other. Including rounds without a saboteur, and requiring evidence-based conclusions, should help address that.

### Slide 11 — Decision Requested

I'm asking for approval to build this small prototype and test whether the investigation loop and AI witness improve the experience.

A Hold would mean resolving critical issues first, such as leaked secret objectives, insufficient evidence to distinguish sabotage from accidents, or unreliable witness statements.

I'll remain responsible for creative and production decisions, while AI tools support development and testing.
