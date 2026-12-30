# Trace an AI-generated game asset from export back to its prompt

[Home](../README.md) · [简体中文](ai-asset-workflow.zh-CN.md) · [Example CSV](../templates/review-lab/decisions.csv)

The title screen shipped. An artist wants a little more room on the left. Which batch supplied `001.png`? In this fictional example it was **Run-08**, and the record explains why.

## Work backwards from the export

1. Find `Exports/Citadel-title.png` in the CSV column `export_path`. The same row points to `Run-08/001.png`. The kit contains records only. Image paths are illustrative.
2. Compare [note B](../templates/review-lab/Run-08/001.md) with [note A](../templates/review-lab/Run-07/001.md). Both runs used seed 4271. Prompt v2 asked for room at the top left. The first tower overlapped the heading. The second composition fits two lines of type.
3. A loading screen without text might benefit from the clearer arch in A. Record a separate decision for that use and keep the previous handoff.

## Repeat with your own files

Leave each batch where the generator saved it. Copy the [blank shortlist](../templates/ai-image-review/shortlist.csv). Use one row per candidate and enter the relative path, known model and version, prompt revision, seed, dimensions and intended use. Leave unknown fields blank. The same seed alone cannot guarantee a match.

In TroveBench, tag by use and compare the two finalists side by side. Check at display size with the actual title in place. Save the decision in the [selection log](../templates/ai-image-review/selection.md) and record the export path, edits and rights check.

[Practice the comparison](compare-images.md) · [Image guide](https://www.trovebench.com/en/guides/organize-ai-images/) · [Find both notes with MCP](mcp-inventory.md)
