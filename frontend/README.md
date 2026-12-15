# 题火社区版前端

Vue 应用提供笔记诊断工作台、结果报告和公开文档页面。部署和后端配置见[自部署指南](../docs/deployment/install.md)。

在仓库根目录安装依赖后，先用 `bun run dev:server` 启动后端，再在另一个终端运行 `bun run dev:frontend`。前端开发地址以 Vite 启动输出为准。

| 目录 | 职责 |
| --- | --- |
| [src/pages](src/pages) | 页面与路由级编排 |
| [src/features/analysis](src/features/analysis) | 诊断填写、任务状态和报告展示 |
| [src/features/onboarding](src/features/onboarding) | 工作台引导的章节、锚点和进度 |
| [src/features/documents](src/features/documents) | 公开文档与安全 Markdown 渲染 |

在仓库根目录运行 `bun run --cwd frontend test` 执行单元测试，运行 `bun run --cwd frontend build` 执行类型检查并生成静态站点。
