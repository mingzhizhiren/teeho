# @teeho/content-metrics

题火工作区内共享的 TypeScript 包，提供笔记文字与媒体结构提取，以及互动观察的比较和评分。

| 入口 | 用途 |
| --- | --- |
| [structure.ts](structure.ts) | 提取标题、正文、段落与话题结构指标 |
| [media.ts](media.ts) | 提取图片与视频结构指标 |
| [longest.ts](longest.ts) | 提取最长结构指标及对应位置 |
| [observations.ts](observations.ts) | 比较互动观察及进行窗口内评分 |

公开工作区 API 由 [index.ts](index.ts) 导出。在仓库根目录运行 `bun test packages/content-metrics` 可执行包内测试。
