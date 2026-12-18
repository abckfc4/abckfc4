# abckfc4

在 DeepSeek Harness（DSH）上做本地优先的插件：给 agent 留一条不丢原话的记忆轨，管住推理里的重复循环，再把做过的项目摆出来。

## DSH 插件

### dsh-memory-tracks · 多轨记忆

> 压缩可以降采样，原文不许消失。

本地原文轨、带出处的事实轨、线索、日记、经验与反思报告。每条事实有 `ref` 指回原话，每条新决定能带 `supersedes` 指向被取代的旧条——取代不删。支持字面召回、可选本地语义检索和反思报告；默认不调用外部模型。

- 31 个工具，查原文、记事实、追线索、写日记、做反思
- 反思先进尾部近 3 天，再从头回填历史；游标落盘，每天默认最多 2 次
- 安装：`dsh plugin --profile desktop add github:abckfc4/dsh-memory-tracks`
- [仓库与文档](https://github.com/abckfc4/dsh-memory-tracks) · [v1.0.0 Release](https://github.com/abckfc4/dsh-memory-tracks/releases/tag/v1.0.0)

### dsh-think-loop-guard · 思考循环守卫

检测模型推理流里退化的重复循环，打断这一步，并通过 DSH 的 `agent/request-error` 重试；不改提示词，不动对话历史，可见输出不受影响。无运行时依赖，Node >= 22，14 项测试。

- [GitHub](https://github.com/abckfc4/dsh-think-loop-guard) · [npm](https://www.npmjs.com/package/dsh-think-loop-guard) · [Release v0.1.2](https://github.com/abckfc4/dsh-think-loop-guard/releases/tag/v0.1.2)
- 安装：`dsh plugin --profile desktop add dsh-think-loop-guard`

## 还有

- [Showcase Wall](https://abckfc4.github.io/showcase-wall/) — 把 GitHub 仓库和项目做成可搜、可点、能自动部署到 GitHub Pages 的作品墙。
