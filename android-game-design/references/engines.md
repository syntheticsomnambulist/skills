# Choosing an engine

Ask: 2D or 3D, what the team already knows, how interface-heavy the game is, target devices, needed SDKs (ads, billing, on-device AI), and budget.

| Option | Fits | Watch for |
|---|---|---|
| Godot | 2D, small teams, open source | Some mobile SDKs rely on community plugins |
| Unity | 3D, broad SDK and asset ecosystem | Licensing terms, build size |
| Native Kotlin with Compose or Canvas | Menu and text heavy sims, direct access to Android APIs | You build game tooling yourself; Android only |
| libGDX | Code-first 2D in Java or Kotlin | No visual editor by default |
| Web tech in a wrapper | Quick prototypes, text games | Performance and device integration |

Familiarity usually beats features. Recommend one option, give the main reason and the main risk, and confirm current licensing and plugin support in official docs. Keep simulation logic independent of the engine where practical.
