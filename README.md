# TroveBench · Local game asset manager

**English** · [简体中文](README.zh-CN.md)　|　[Try Skycrest in your browser](https://www.trovebench.com/try/?lang=en&library=skycrest) · [Download the app](https://www.trovebench.com/en/download/) · [Download the 45-second demo · silent MP4](https://github.com/aaacat6/trovebench-resources/raw/main/media/trovebench-en.mp4)

You remember the stone bridge and the waterfalls. Which of those hundred AI-generated images made it into the game?

[TroveBench](https://www.trovebench.com/en/) lets you browse the folders your game already uses. Compare two versions of a scene, turn a 3D model around, and listen to a sound effect alongside the design notes. The files keep their original paths.

[![The Skycrest web demo with scene art, a GLB dragon, sound waveforms and Markdown notes in the same folder view](media/trial-en.webp)](https://www.trovebench.com/try/?lang=en&library=skycrest)

## Local MCP server and game asset review examples

[Download the free practice kit](https://github.com/aaacat6/trovebench-resources/raw/refs/heads/main/templates/review-lab.zip) with two notes, a completed selection CSV and a blank checklist. These fictional records work offline.

1. [Find game assets by tag with a local MCP server](guides/mcp-inventory.md). Have a trusted assistant distinguish two identical filenames by their relative paths.
2. [Trace an AI-generated image to its prompt](guides/ai-asset-workflow.md). Follow an export back to the original batch and the reason it was selected.
3. [Review 3D textures, audio and video revisions](guides/asset-review.md). Keep existing Unity or Godot paths and verify the handoff in the game.

Local MCP requires [TroveBench desktop for Mac or Windows](https://www.trovebench.com/en/download/). Connected assistants can modify files. Read the [permissions guide](https://www.trovebench.com/en/guides/ai-and-local-mcp/) first.

## Free templates

Unzip a starter kit into a new folder. Both kits work with a file manager and a text editor, even without TroveBench.

| Kit | Inside | Get started |
| --- | --- | --- |
| [Game project](templates/game-project/) | 22 folders for design, art, audio and code, plus a level review sheet | [Download ZIP](https://github.com/aaacat6/trovebench-resources/raw/refs/heads/main/templates/game-project/game-project-en.zip) |
| [AI image review](templates/ai-image-review/) | Two batches, a CSV shortlist, a decision log and a folder for exports | [Download ZIP](https://github.com/aaacat6/trovebench-resources/raw/refs/heads/main/templates/ai-image-review/ai-image-review-en.zip) |

To get both kits and the demos together, choose **Code → Download ZIP** at the top of this repository.

Already have a project? Copy just the [level review sheet](templates/game-project/level-review.md) or the [image selection log](templates/ai-image-review/selection.md). Leave files referenced by your engine where they are.

## Should the player reach the citadel at sunset or in daylight?

[![Sunset and daylight views of the citadel, with the bridge visible in both versions](media/compare-en.webp)](guides/compare-images.md)

- **[Compare the two scenes](guides/compare-images.md)** and record which version makes the route easier to spot.
- **[Review a level](guides/level-review.md)** with a lighting brief, a 3D dragon and a spell sound in the same sample project.

The browser demo uses sample files and resets on reload. To work with your own folders, see the [desktop guide](https://www.trovebench.com/en/docs/) or [browse all guides](https://www.trovebench.com/en/guides/).

## Feedback

[Report a bug or suggest a feature](https://github.com/aaacat6/trovebench-resources/issues/new/choose) in English or Chinese. Issues are public. Send account and purchase questions to [support@trovebench.com](mailto:support@trovebench.com).

This is the official TroveBench resource repository. The app is proprietary. The templates are free to use and adapt in your projects.
