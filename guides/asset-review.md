# Review 3D textures and sound revisions in a game project

[Home](../README.md) · [简体中文](asset-review.zh-CN.md) · [Copy the checklist](../templates/review-lab/checklist.md)

A dragon raises its wings as the player reaches the bridge. After a revision, a wing looks wrong and the spell sounds late. Start with the [sample level](level-review.md). The comparison steps below use TroveBench desktop 0.1.20 and your own files.

| Asset | Check on desktop | Retest in the game |
| --- | --- | --- |
| Scene | Zoom both images together and inspect the arch and gate | Check the route at gameplay distance and target resolution |
| Model | Rotate to the back, inspect the wing membrane and record the paths of external textures the model uses | Check materials, normals and transparency after import |
| Audio or video | Play both takes in sync. Listen for leading silence and watch the first visible frame | Record the frame difference between the cast event and the sound |
| Notes | Compare both documents and check filenames and decisions | Record the chosen revision and game build |

## Keep existing engine paths

- **Unity example** · A project contains `Assets/Dragon/Dragon.glb` and `Assets/Dragon/Wing.png`. Keep review notes next to the project and record both project-relative paths. Preserve the accompanying .meta files. Use the engine editor for moves and verify references afterwards.
- **Godot example** · The scene uses `res://art/dragon.glb`. In a project-relative sheet record `art/dragon.glb` and keep the engine reference separately. Reopen the scene after a path change.
- **Dependencies** · Keep external .bin files and textures with their .gltf file. Install Blender for .blend previews. Check the result again in the engine.

These paths are examples. TroveBench indexes existing folders. Moving or renaming an item changes the original on disk. Practice on a copy and keep your project under version control or backed up.

[Level review walkthrough](https://www.trovebench.com/en/guides/game-asset-management/) · [Project folder kit](../templates/game-project/)
