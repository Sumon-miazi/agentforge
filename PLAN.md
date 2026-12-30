# AgentForge Plan v2 — Suman, Quill, Gemini checked

Status: draft for Suman + Gemini check. After approval: update GitHub repo `Sumon-miazi/agentforge`, then add goal steps to Life Dashboard one by one.

## Who / constraints
Suman Miazi, BSc CSE, past basics C/Python/Android/Blender, no coding 3 years, shaking off rust. Admin in KSA, wake 4:50, office 6:00–18:00. Pace 45 min/day, 5 days/week, optional weekend extra. Python 3.12, standard library first. Zero copy-paste: Suman types core code and tests; AI gives plain-English spec + one small failing test idea, reviews, explains errors by exact line. One concept/session, one file, 20–40 new lines, proof + recap. Done = understood + runnable proof.

## Goal
Reusable modular Python AI agent backend like Blender nodes, strict inputs/outputs, examples as plugins, core never breaks. Node flow: Sensor -> Brain -> Action -> World -> Reward, with reset(), step(action), headless training, save/load, replay recorder.
Not throwaway. Later: visual drag-node UI, deep RL/PPO, Blender/Godot adapters.

## Locked order (proposed)
1. Zero copy-paste workflow
2. Tiny node socket contract
3. 5x5 grid world, reset/step, terminal view
4. Replay recorder JSON format, implement after loop works
5. Q-learning seeker vs rule-based hider
6. Reward personality swaps
7. Plugin #2 choice at reuse gate (Warehouse Picker recommended, Safety Bot, Smart Thermostat stretch)
8. Extract clean interfaces only when Plugin #2 forces it

## Tiny contract v0
- Observation: dict with agent position, target position, walls/nearby, step count, done flag. Version field.
- Action: one of "up", "down", "left", "right", "stay" (later worlds map their own actions).
- Step result: observation, reward number, done true/false, info dict with reason.
- World methods: reset(seed) -> observation; step(action) -> step result.
- Brain methods: choose(observation) -> action; learn(old_obs, action, reward, new_obs, done); save(path); load(path).
Execution loop every tick: Sensor reads World -> Brain picks action -> World updates -> Reward scores -> Recorder logs -> Trainer repeats.
Start dictionaries; dataclasses only after classes are relearned.

## Roadmap
### Weeks 1–4: foundations + grid
W1 Setup: Python 3.12 venv, clone repo, session log, variables/lists/loops refresher through grid printing.
W2 Functions/conditions/coordinates: move character, walls block, terminal symbols H/S/. .
W3 Classes one at a time + contract: World reset/step, RandomBrain, RuleBrain swap.
W4 Trainer/logger/recorder: episodes, reward reasons, JSON replay, save/load, first tests.
Gate: character moves cleanly, illegal action rejected, replay loads, Suman explains loop in own words.

### Weeks 5–12: Q-learning Plugin #1
Reward design, exploration vs exploitation, Q-table dictionary, training headless, graphs/summary, seeker vs rule-based hider 5x5, boxes/door only if gate passes, personality reward swaps, beat Random baseline over multiple seeds.
Gate: trained seeker beats random, brain save/load replay works, no copy-paste code Suman cannot explain.

### Weeks 13–20: reuse + publish path
Plugin #2, extract interfaces from real pain, golden example regression run after core changes, terminal/matplotlib/Pygame visual, ML prediction from logs with baseline, tiny neural taste only if Q solid, docs, clean install test, TestPyPI then PyPI decision, graduation test: Suman adds a new simple Brain unaided and explains full flow.

## Risks / fallbacks
Over-engineering: concrete first. Unstable multi-agent: one learning brain. Library friction: stdlib first. Python version: pin 3.12 venv. Stuck: hint ladder, 20-min rule, commit before change, AI explains error not fixes. Scope growth: park in Later list. Name/package: check AgentForge availability early before publication.

## After approval steps
1. Suman checks this plan with Gemini (copy-paste).
2. Quill updates repo PLAN.md / DECISIONS.md / GEMINI_REVIEW.md with approved version only.
3. Add Life Dashboard goal steps one by one: Setup, Grid, Contract, Recorder, Q-learning, Hide&Seek, Personality swaps, Plugin #2, Publish.
4. Session 1 at PC only.

## Gemini approval tweaks (2026-12-30)
Approved with 3 tweaks: illegal action = stay in place + small penalty (not crash); World enforces max_steps (e.g. 50) so episodes cannot hang; Brain save/load are stubs until Q-learning table exists in Week 5+. Week 3 classes may spill into Week 4, normal.
