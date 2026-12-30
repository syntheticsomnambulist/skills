# Multi-provider, role-based AI

Default for AI-driven games: support OpenAI, Anthropic, Gemini and NovelAI from the start, and choose a model per job, not per game.

## Layers
1. **Game logic** requests a role ("plan", "narrate"). It never names a vendor or model.
2. **Role router** maps each role to a provider, model, parameters and fallback chain, from config.
3. **Provider adapters** translate a common request and response into each API.

## Starting roles
| Role | Job | Favor | Output |
|---|---|---|---|
| Planner | NPC goals, world events, consequences | Reasoning strength | Structured, validated |
| Narrator | Prose, dialogue, atmosphere | Writing quality, voice | Free text |
| Utility | Classify intent, extract facts, summarize memory | Speed, low cost | Structured |
| Guard | Check input and output | Reliability | Allow or block |

Add a role only when its needs differ. Several roles may share one model. Every extra call adds latency and cost, so run background work ahead of time and keep the player-facing path to as few calls as possible.

## Handoff
Planner decides, game validates and applies, Narrator describes what actually happened. Give the Narrator only what the speaker should know. Do not parse game state back out of narration.

## Adapters
- Declare capabilities per model (structured output, tool calls, streaming, system prompt, context size) and route on them.
- Normalize errors, refusals, token counts and finish reasons.
- Write prompts per role, with per-model overrides where needed. One prompt will not behave the same everywhere.
- Do not assume an OpenAI-compatible endpoint supports every OpenAI feature.
- NovelAI: treat it mainly as a Narrator option. Verify its current text API, structured output support, limits and third-party terms before relying on it.

## Fallbacks
- Each role needs a working fallback, ending in authored content. The game must run with only one provider configured.
- Check fallbacks for structured roles return valid output.

## Keys: bring your own (default)
The player supplies keys and pays their provider. The app calls providers directly, so no backend is needed.

- **Setup:** one screen per provider with a link to where keys are issued, paste field, test button, and remove button. Explain failures plainly (bad key, no credit, rate limit, offline).
- **First run:** let players try the game before adding a key, using authored content or a canned demo. State early that AI features need their own account and may cost money.
- **One key is enough:** ship a preset per provider that fills every role that provider can handle. Offer mixed presets when several keys exist, and per-role overrides under advanced settings.
- **Cost control:** the player is paying. Show usage per session, offer an economy preset and a spending or call limit, cap retries and context size, and ask before large background jobs.
- **Storage:** encrypt with Android Keystore-backed storage, exclude from backups, logs, crash reports and save exports, and send only to that provider.
- **Disclosure:** say what game data and player text goes to which provider.
- Check each provider's current terms allow this use.

Use developer-paid calls only if asked; those keys stay on a server with authentication and rate limits, never in the app.

## Evaluation
Keep fixed scenarios per role and run them across every configured model before changing a default. Compare validity, quality, latency and cost. Log role, model and prompt version, without keys.
