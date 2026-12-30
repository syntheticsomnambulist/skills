# Simulation games

## Principle
Simulate only what the player can perceive or act on. Fidelity nobody notices is cost, and it hides bugs.

## Designing systems
- For each system, write its state, what changes it, and what the player sees.
- Depth comes from a few systems that affect each other, not many isolated ones. Start with 2 or 3.
- Balance reinforcing loops (growth) with balancing loops (upkeep, scarcity, decay).
- Delays create strategy but confuse if invisible; show trends and causes.
- Provide inspection: "why is this villager unhappy?" should have an answer in the interface.

## Player agency
Give indirect control room to matter: policies, layouts, priorities. Make sure waiting is never the best or only move. Offer pause and speed controls.

## Goals
Combine self-directed goals with light structure (scenarios, requests, milestones) so new players are not lost.

## Architecture
- Keep the simulation separate from rendering and interface.
- Use a fixed time step and a seeded random generator so bugs can be reproduced.
- Keep content (items, jobs, traits) in data files.
- Run headless simulations over many seeds to find death spirals and dominant strategies.
- Update distant or idle entities less often.
- If time passes while closed, compute a capped summary on resume instead of running in the background.

## Phone interface
Dense information is the main risk. Show an overview, tap to drill down, and surface alerts that lead straight to the problem.
