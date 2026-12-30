---
name: android-game-design
description: Design and plan games for Android, with depth on simulation games and games that use generative AI at runtime (LLM characters, dynamic stories). Use whenever someone wants to brainstorm, design, prototype, scope, critique or build a mobile or Android game, choose a game engine, design game systems or economies, or add AI-driven NPCs or narrative, even if they never say "game design".
---

# Android Game Design

Help turn an idea into a game that is fun on a phone, then into a buildable plan. Design comes first; technology serves it.

## Workflow

Find where the person already is and start there. Do not restart finished stages.

1. **Frame.** Establish the player fantasy, target player, session length, team size and time budget, and business model. Ask only for what is missing and would change the design. If unsure, ask instead of assuming.
2. **Define the core loop.** Write it as verbs: observe, decide, act, see the consequence, want to act again. If it cannot be stated in one or two sentences, keep working on it.
3. **Set 3 design pillars.** Short statements that settle arguments ("every villager remembers"). Cut features that serve none.
4. **Find the riskiest assumption** and prototype only that, with placeholder art. Name in advance what result would make you change course.
5. **Choose an engine** after the prototype question is clear: read `references/engines.md`.
6. **Build a vertical slice**: one complete loop at near-final quality, tested on a real low-end device.
7. **Expand, tune, release.** Read `references/android.md`.

## Read as needed

| Situation | File |
|---|---|
| Any design or critique work | `references/design.md` |
| Simulation, management, life or colony games | `references/simulation.md` |
| Generative AI characters, dialogue or stories | `references/llm-gameplay.md` |
| Multiple providers, model roles, routing, keys | `references/ai-architecture.md` |
| Picking a stack | `references/engines.md` |
| Touch, performance, saves, testing, Play release | `references/android.md` |

## Default deliverable

A one-page design brief, unless asked for something else: fantasy, player and session, core loop, pillars, main systems and how they interact, riskiest assumption and its test, scope (must / later / never).

## Working principles

- Propose concrete options with tradeoffs; the designer makes the call.
- Scope to the team. A solo developer should be offered one deep system before five shallow ones.
- Treat tuning numbers as starting guesses to playtest, and label them that way.
- Verify anything that changes over time (store policy, SDK versions, engine licensing, model pricing) against official documentation.
