# 用本地 MCP 查找游戏素材，分清两个同名文件

[返回首页](../README.zh-CN.md) · [English](mcp-inventory.md) · [练习包](https://github.com/aaacat6/trovebench-resources/raw/refs/heads/main/templates/review-lab.zip)

两次生成都留下了 `001.md`。让 AI 助手通过 TroveBench 桌面版的本地 MCP 服务查找它们，再用文件夹和标签核对结果。只用网页示例库无法连接电脑上的 MCP 服务。

## 准备两份记录

1. 把练习包解压到新目录，用桌面版打开 `review-lab`。给 `Run-07/001.md` 和 `Run-08/001.md` 加上 `TB-Lab` 标签。不要给其他文件加这个标签。
2. 在桌面端按该标签筛选，确认结果为两项。打开「设置 → 本地 MCP」，确认服务已开启。
3. 在同一台电脑上使用可信且能配置 MCP 的助手。选择「复制连接提示词」，交给助手配置。如果客户端需要重新加载，请先重启会话。不要把令牌、凭据文件或含私人路径的配置贴进公开讨论。

**权限说明**　已认证客户端可以读写绑定的素材库。下面的指令只要求读取，无法撤销写入权限。本地 MCP 也不保证模型在本机运行。建议使用隔离的测试环境，避免暴露其他项目。

## 可复制的清点指令

> 用 list_roots 确认名为 review-lab 的练习库。如果没有唯一匹配就停止。仅查询这个库，用 list_tags 找到 TB-Lab，再用 list_entries 递归筛选该标签，按 nextCursor 读取所有页。用 get_entry_info 核对每条匹配记录。只输出相对路径和标签，按路径排序。不读取文件正文，不改动文件或标签，不输出绝对路径。

预期清单如下。这里展示的是给人阅读的结果，工具返回的原始字段可能更多。

| 相对路径 | 标签 |
| --- | --- |
| Run-07/001.md | TB-Lab |
| Run-08/001.md | TB-Lab |

少了一项时，检查标签是否加在文件上、是否递归查找、是否只读了第一页。列出两次相同路径时，要求助手保留相对路径并去重。结束后按需关闭服务或撤销连接。

现在打开 [B 稿笔记](../templates/review-lab/Run-08/001.md)，看看为什么它更适合标题页。继续查看[从生成批次追到交付文件](ai-asset-workflow.zh-CN.md)和[官网的连接与数据说明](https://www.trovebench.com/zh/guides/ai-and-local-mcp/)。
