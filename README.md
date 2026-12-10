<div align="center">

<img src="docs/media/pipeline.jpg" alt="ReelForge 八阶段短视频生产监管台架构与状态机示意" width="100%">

# ReelForge

**Agent 驱动的短视频内容生产监管台。**<br>
后台独立 Worker 跑完「选题 → 脚本 → 素材 → 配音 → 剪辑 → 字幕 → 润色 → 交付」八个阶段；每一步都停在人工审核关口，通过才解锁下游，指段批注自动带入返工。

[核心机制](#核心机制) &nbsp;·&nbsp; [已实现能力](#已实现能力) &nbsp;·&nbsp; [本地运行](#本地运行) &nbsp;·&nbsp; [技术栈与目录](#技术栈与目录)

<sub>An agent-driven short-video production studio with a human review gate at every stage, an independent Node worker (Playwright cards, MiniMax TTS, FFmpeg), and one-click delivery packaging.</sub>

</div>

---

## 核心机制

流水线是一套**带人工审核卡点的阶段状态机**：

```text
pending ──► working ──► awaiting_review ──┬──► approved (解锁下一阶段)
                                          └──► changes_requested (批注注入返工)
```

- **上游锁定下游**：每阶段完成后自动停在 `awaiting_review`，防止前一步跑偏污染后续素材、配音和剪辑。
- **精细化批注返工**：在 Web 监管台直接回放支持 Range 的音视频草稿，按具体段落写批注并打回；Worker 通过 `guided()` 将批注精确拼接至模型上下文定向修订，而非推倒重来。
- **终审自动打包**：最终阶段通过后自动产出成片、竖版封面与发布文案（`caption.txt`），打包下载。

## 已实现能力

| 组件 | 当前实现 |
| --- | --- |
| **Web 监管台**（`app/` · `components/`） | Next.js App Router + Tailwind v4 + Prisma SQLite，支持项目列表、8 阶段状态流转、草稿流式播放、批注打回与交付包下载 |
| **独立后台 Worker**（`worker/`） | 独立 Node 进程循环执行 `poll → claim → execute → submit`，内置 8 阶段执行器（`worker/stages.mjs`）与可配置内容品味手册（`worker/playbooks/`） |
| **视觉与素材生成**（`worker/cards.mjs`） | Playwright 渲染高对比 HTML 信息卡与动态字幕帧，支持视觉模型抽帧自检 |
| **整片配音与合成**（`worker/ffmpeg.mjs`） | 接入 MiniMax 整片一次配音（自动剥离括号舞台提示词），FFmpeg 统一像素宽高比与竖/横版成片封装 |

> 当前默认单 Worker 串行认领（并发 = 1）；若扩展至多 Worker 并发，需补齐原子认领与产物版本校验。

## 本地运行

```bash
git clone https://github.com/ChenJiangxi/reelforge.git
cd reelforge
pnpm install
pnpm prisma generate
pnpm db:push          # 初始化 SQLite 数据库
pnpm db:seed          # 写入示例项目数据
pnpm dev              # 启动 Web 监管台：http://localhost:3000
```

启动后台生产 Worker（需在 `.env` 中配置模型与配音密钥）：

```bash
bash worker/start.sh
```

## 技术栈与目录

- **Web**：Next.js (App Router, TypeScript) · Tailwind CSS v4 · Prisma + SQLite
- **Worker**：Node.js ESM · Playwright · FFmpeg / FFprobe · OpenAI 兼容 LLM · MiniMax TTS

```text
app/                # Next.js 页面与 Route Handlers API
components/         # 监管台审核面板、播放器与阶段卡片
lib/                # 数据库访问、鉴权与交付打包逻辑
prisma/             # Project / Stage 数据模型与种子脚本
worker/
├── index.mjs       # poll / claim / submit 轮询主进程
├── stages.mjs      # 8 阶段执行器与批注返工逻辑
├── cards.mjs       # Playwright 卡片与字幕渲染
├── ffmpeg.mjs      # FFmpeg / FFprobe 音视频封装
├── llm.mjs         # 文本与视觉自检调用
├── prompts.mjs     # 各阶段提示词组装
└── playbooks/      # 内容品味与风格规则手册
```
