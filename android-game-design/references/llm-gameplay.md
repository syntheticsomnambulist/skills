# Generative AI at runtime

Provider-agnostic. For provider support and model roles, also read `ai-architecture.md`.

## Is it needed?
Use a model where open-ended language is part of the fun. Use authored content, rules or utility AI for anything that must be exact, fair or instant. Test: what does the player do that they could not do with written content?

## Keep the game in charge
The code owns the truth: inventory, money, relationships, quest state. The model narrates and proposes.

1. Game sends a compact state summary, character sheet and allowed actions.
2. Model returns structured output, for example `{"say": "...", "action": "give_item", "args": {"id": "bread"}}`.
3. Game validates schema, legality and limits, then applies or rejects.
4. Invalid or slow response falls back to authored content.

Never grant rewards or change state because the text claims it happened. Treat player input as untrusted: players will try to talk characters into anything.

## Memory
Keep structured facts in the save file, a short window of recent dialogue, and summaries of older events. Retrieve only what is relevant. Do not send the whole history.

## Where it runs
| Option | Gains | Costs |
|---|---|---|
| Cloud | Strongest models, any device | Per-use cost, latency, needs network |
| On-device | Offline, private, no per-call fee | Limited device support, weaker models, size, heat, battery |
| Hybrid | Flexibility | Two paths to test |

Default to players bringing their own keys; see `ai-architecture.md`.

## Cost and latency
Estimate calls per session x tokens per call x price to tell players what a session is likely to cost them. Reduce with small models for routine lines, caching, and generating ahead of time. Stream text or cover waits with in-world behavior. Decide what happens when a player hits a limit or goes offline.

## Safety and policy
- Google Play requires apps generating AI content to prevent restricted content and to let users report or flag offensive output without leaving the app. Check the current policy (search "Google Play AI-Generated Content policy") before release.
- Do not rely on any provider's filtering, which varies widely. Filter input and output in the game, set age rating honestly, and disclose data sent off device in the privacy policy and Data safety form.
- Red-team with hostile prompts.

## Testing
Outputs vary, so test properties: valid schema, legal actions, stays in character, no secrets leaked, latency within budget. Keep a fixed scenario set and rerun it after any prompt or model change. Provide a mock model for offline development.
