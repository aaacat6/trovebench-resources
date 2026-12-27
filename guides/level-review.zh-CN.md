# 不挪动原文件，做一次关卡评审

[← TroveBench](../README.zh-CN.md) · [English](level-review.md)

玩家走过石桥，看见红龙，听见施法声。他能看懂往哪走、什么时候躲吗？先把三个提示拆开看，最后再回到引擎里一起验证。

打开[《苍穹剑录》示例库](https://www.trovebench.com/try/?lang=zh&asset=model)，在本地留一份[关卡评审表](../templates/game-project/level-review.zh-CN.md)。网页示例刷新后会重置。

[![红龙 GLB 模型预览，右侧显示三角面数和相对路径](https://www.trovebench.com/guides/model-zh.webp)](../media/model-zh.webp)

1. **看轮廓。** 双击红龙模型（赤龙俯冲，原文件名 `Crimson_Dive.glb`），拖动鼠标绕到背后，看看翼尖和尾巴在哪里重叠。切到「实体加线框」查看布线。三角面数可以在这里确认，性能要在游戏里实测。
2. **看路线。** 搜索「圣城灯光笔记」或 `Citadel_Lighting_Notes_v01.md`，读完光照要求，再[对比白天和黄昏的石桥](compare-images.zh-CN.md)。记下第一眼看到的地标。
3. **听提示。** 选中「符文施法清音」（`Rune_Cast_Chime_v01.mp3`），按空格试听。记下第一声清晰的铃响，回到引擎里对照法术亮起的那一帧。

## 交接示例

| 素材 | 观察记录示例 | 下一步 |
| --- | --- | --- |
| 红龙 | 从背面看，翅膀遮住了尾巴。 | 换到玩家的镜头角度复查。 |
| 石桥 | 白天更容易看出进城的路线。 | 打开游戏界面，检查小地图是否挡路。 |
| 施法音效 | 铃声起点清楚。 | 对齐第一道闪光，回放确认。 |

换成自己的项目时，给每项素材补上相对路径和版本号，让模型与它引用的材质、贴图留在原处。[继续阅读游戏素材管理指南](https://www.trovebench.com/zh/guides/game-asset-management/)
