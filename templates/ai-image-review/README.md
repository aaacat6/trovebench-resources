# AI image review · AI 图片选稿

[English ZIP](https://github.com/aaacat6/trovebench-resources/raw/refs/heads/main/templates/ai-image-review/ai-image-review-en.zip) · [中文 ZIP](https://github.com/aaacat6/trovebench-resources/raw/refs/heads/main/templates/ai-image-review/ai-image-review-zh.zip)

## English

1. Unzip the kit. Keep each generation batch in its own folder, such as `Run-01` or `Run-02`. If the images are already organized, put the two blank files beside your existing batches.
2. Add a row per candidate to [shortlist.csv](shortlist.csv). Use file paths such as `Run-02/001.png`. For long seeds, import the seed column as text.
3. Fill in [selection.md](selection.md). Save only the finished export in `Delivery`. Keep the original file and the reason you chose it.

[Work through an example with two castle scenes](../../guides/compare-images.md) · [Back to TroveBench](../../README.md)

## 中文

1. 解压后，每次生成的图片分别放在 `批次-01` 和 `批次-02` 这样的目录里。已有批次目录时，只需把两份空表放到旁边。
2. 在[候选清单](shortlist.zh-CN.csv)中给每张候选图填一行，路径可以写成 `批次-02/001.png`。种子数字较长时，把这一列按文本导入。
3. 写下[选稿记录](selection.zh-CN.md)，把最后导出的版本放进 `交付`。原图和选稿理由都保留下来。

[跟着两张城堡图试一次](../../guides/compare-images.zh-CN.md) · [返回 TroveBench](../../README.zh-CN.md)
