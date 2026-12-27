# Review a game level without moving its files

[← TroveBench](../README.md) · [简体中文](level-review.zh-CN.md)

The player crosses the bridge, spots a dragon, then hears a spell. Can they tell where to go and when to dodge? Review each cue separately before you test them together in the engine.

[Open the Skycrest sample](https://www.trovebench.com/try/?lang=en&asset=model) and keep a local copy of the [level review sheet](../templates/game-project/level-review.md). The web demo resets when you reload it.

![Crimson Dive in the GLB viewer with the triangle count in the inspector](../media/model-en.webp)

1. **Check the silhouette.** Double-click `Crimson_Dive.glb`. Drag to see the dragon from behind. Where do the wing tips overlap its tail? Switch to **Solid + wire** to see the geometry. The triangle count describes this model. Measure performance in the game.
2. **Check the route.** Search for `Citadel_Lighting_Notes_v01.md`. Read the lighting brief, then [compare the bridge in daylight and at sunset](compare-images.md). Write down the first landmark you noticed.
3. **Check the cue.** Select `Rune_Cast_Chime_v01.mp3` and press Space to listen. Note the first distinct sound. In the engine, compare it with the frame where the spell becomes visible.

## Example handoff

| Asset | Observation to record | Next check |
| --- | --- | --- |
| Dragon | The tail disappears behind a wing in the rear view. | Check it at the player's camera angle. |
| Bridge | The route is easier to read in daylight. | Test it with the HUD on. |
| Spell | The chime has a distinct attack. | Align it with the first flash and replay. |

For your own project, record the relative path and revision for each file. Keep external textures and materials with their model. [More on game asset management](https://www.trovebench.com/en/guides/game-asset-management/)
