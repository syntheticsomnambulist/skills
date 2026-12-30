# Android build and release

## Input and layout
- Touch targets at least 48dp. Keep main actions within thumb reach; do not rely on hover or precision.
- Pick portrait or landscape deliberately. Handle notches, system bars, back gesture, tablets and foldables.
- Support text scaling, color-independent cues, separate volume controls, and reduced motion.

## Performance
- Set a frame rate and memory budget, then profile on a real low-end phone early.
- Watch heat and battery during long sessions; lower frame rate when idle.
- Keep downloads small; load large assets on demand.

## Lifecycle and saves
- Save on pause, not only on exit: the system can kill a background app.
- Version the save format and test upgrades from old saves. Write atomically.

## Release
- Check current official requirements for target API level, app bundle format, new developer account testing, content rating, Data safety, billing, ads and families policies. These change often.
- Use internal and closed testing tracks, then staged rollout. Monitor crashes and ANRs.
- Instrument only what answers a design question, such as where players quit.
