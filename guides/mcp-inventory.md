# Find game assets by tag with a local MCP server

[Home](../README.md) · [简体中文](mcp-inventory.zh-CN.md) · [Download the practice kit](https://github.com/aaacat6/trovebench-resources/raw/refs/heads/main/templates/review-lab.zip)

Two batches contain a note named `001.md`. Ask an AI assistant to find both through the local MCP server in TroveBench desktop. Verify the paths against the desktop tag filter. The browser demo cannot connect to your local library.

## Prepare two matching files

1. Extract the kit into a fresh folder and open `review-lab` in the desktop app. Apply the tag `TB-Lab` only to `Run-07/001.md` and `Run-08/001.md`.
2. Filter by that tag in the app. Expect two files. In **Settings → Local MCP**, check that the service is running.
3. Use **Copy connection prompt** with a trusted assistant that can configure MCP on the same computer. Reload its session if required. Keep tokens, credential files and private paths out of public discussions.

**Permissions** · Authenticated clients can read and edit connected libraries. A request to read only does not revoke write access. A local connection can still send information to a cloud model. Use an isolated test setup without other projects.

## Try this prompt

> Use list_roots to identify the review-lab library. Stop unless there is exactly one match. Within that library only, find TB-Lab with list_tags, filter recursively by that tag using list_entries and follow nextCursor to the last page. Verify each match with get_entry_info. Return just the relative paths and tags, sorted by path. Do not read file contents, make changes or disclose absolute paths.

Expected inventory, formatted for a person to review.

| Relative path | Tag |
| --- | --- |
| Run-07/001.md | TB-Lab |
| Run-08/001.md | TB-Lab |

If a row is missing, check file tags, recursion and pagination. Two identical answers usually mean the assistant dropped the parent folder. Switch off the service or revoke the connection when finished.

Open [the second note](../templates/review-lab/Run-08/001.md) to see why it fits the title screen. Continue to [the AI asset handoff](ai-asset-workflow.md) or [connection and data boundaries](https://www.trovebench.com/en/guides/ai-and-local-mcp/).
