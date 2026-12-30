# AI 生成图太多，怎样从交付文件找回选稿理由？

[返回首页](../README.zh-CN.md) · [English](ai-asset-workflow.md) · [示例清单](../templates/review-lab/decisions.csv)

标题图已经交付，美术要把字再往左移一些。原图到底是哪个批次的 `001.png`？在这组虚构记录中，答案是 **Run-08**。原因就写在选稿表里。

## 从成品倒推

1. 在示例 CSV 的 `export_path` 找到 `Exports/Citadel-title.png`。同一行的 `relative_path` 指向 `Run-08/001.png`。包中只提供记录，图片文件名是示例。
2. 打开 [B 稿笔记](../templates/review-lab/Run-08/001.md)，再看 [A 稿笔记](../templates/review-lab/Run-07/001.md)。两批的种子都是 4271，提示词 v2 增加了左上留白。A 稿的塔尖挡住标题，B 稿能放下两行字。
3. 如果把标题图改成无字的加载图，A 稿的桥拱可能更清楚。重新记录这次用途和选择，保留上次的交付记录。

## 用自己的项目复做

保留生成工具的输出目录。复制[空白候选清单](../templates/ai-image-review/shortlist.zh-CN.csv)，每个候选占一行。手动记录相对路径、已知的模型与版本、提示词版本、种子、尺寸和使用位置。缺少的参数留空。种子相同也不能保证生成结果相同。

在 TroveBench 里给同一用途打标签，选两张图片并排查看，缩到目标尺寸检查标题是否遮挡主角。用[选稿记录](../templates/ai-image-review/selection.zh-CN.md)保存决定，并在导出时填上交付路径、修改说明和许可核对结果。

[在网页示例里练习对比](compare-images.zh-CN.md) · [官网选稿指南](https://www.trovebench.com/zh/guides/organize-ai-images/) · [用 MCP 找回笔记](mcp-inventory.zh-CN.md)
