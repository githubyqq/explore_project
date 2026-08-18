# GitHub Star 增速探索（2026-08-18）

采集时间：**2026-08-18 02:32 UTC**。

核心结论：**当前 star 绝对增速最快的项目是 [`deepseek-ai/deepseek-harness`](https://github.com/deepseek-ai/deepseek-harness)**。仓库于 2026-08-13 创建，采集时已有 **151,552 stars / 15,602 forks**，大约 5 天走完以往头部开源项目数年才能达到的规模。

机器可读快照见 [`../data/snapshot-2026-08-18.json`](../data/snapshot-2026-08-18.json)。

## 数据来源与口径

「增速最快」在公开数据里没有单一官方 API。本次交叉使用了 4 套公开榜 + GitHub REST API 实时元数据：

| 来源 | 窗口 | 排序逻辑 | 快照时间 |
| --- | --- | --- | --- |
| [GitStarClub 2026-08](https://gitstarclub.com/rankings/2026/8) | 2026 年 8 月日历月 | 期间新增 stars（纯增量） | 2026-08-17 |
| [GitHub Trending · Today](https://github.com/trending?since=daily) | 今日 | GitHub 热度算法（以今日新增 stars 为主） | 采集时 |
| [GitHub Trending · This week](https://github.com/trending?since=weekly) | 本周 | 同上 | 采集时 |
| [GitHub Trending · This month](https://github.com/trending?since=monthly) | 本月 | 同上，**不是**纯 star 增量 | 采集时 |
| [Trending8](https://trending8.vercel.app/) | UTC 日 | 绝对新增 stars，过滤 awesome/zombie | 2026-08-17 09:14 UTC |
| GitHub REST API | 实时 | `stargazers_count` 等仓库字段 | 采集时 |

说明：

- **主指标是绝对新增 stars**，不是总 star 数，也不是 fork / issue。
- GitHub 官方 Trending 会混入其他热度信号。最明显的例子：`deepseek-ai/deepseek-harness` 在 GitStarClub / Trending8 断层第一，但未出现在 GitHub 月榜前 22 名。
- GitStarClub 8 月榜把 harness 记为 +54.1k / 总 119.8k（截至 8/17）。采集时 GitHub API 已是 151.6k，说明该项目仍在高速冲星，榜单快照会滞后。

## 头条项目：DeepSeek Harness

| 字段 | 值 |
| --- | --- |
| 仓库 | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) |
| 主页 | https://deepseek.com/harness |
| 简介 | DeepSeek Harness: Everything is a Plugin. |
| 语言 / 许可 | TypeScript / MIT |
| 创建时间 | 2026-08-13T11:56:32Z |
| 实时 stars / forks | 151,552 / 15,602 |
| Topics | `ai-agents`, `cordis`, `dsh`, `dsh-plugin` |
| GitStarClub 8 月增量 | +54,070 |
| Trending8 8/17 单日 | +18,017 |

它是 DeepSeek AI 开源的 agent harness（开发者预览）。架构主张 **everything is a plugin**：模型适配、工具注册、session、sandbox、agent loop 都做成 Cordis 插件。配套内核 [`cordiverse/cordis`](https://github.com/cordiverse/cordis) 在采集当日进入 GitHub 日榜第 2（+957 stars），属于被主仓库带火的上游依赖。

公开报道称其两天内接近 / 超过 10 万 stars，刷新此前由 OpenClaw 保持的开源项目冲星纪录。以创建日到采集日计算，大约 **每天 3 万+ stars**。

## 2026 年 8 月绝对增量 Top 20（GitStarClub）

截至 2026-08-17。`实时 stars` 来自本次 GitHub API。

| 排名 | 仓库 | 语言 | 8 月新增 | 实时 stars | 一句话 |
| ---: | --- | --- | ---: | ---: | --- |
| 1 | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | TypeScript | +54.1k | 151,552 | 插件化 agent harness |
| 2 | [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | +22.9k | 220,446 | 面向真实工程的 Agent Skills |
| 3 | [diegosouzapw/OmniRoute](https://github.com/diegosouzapw/OmniRoute) | TypeScript | +14.0k | 49,875 | 免费多模型 AI 网关 |
| 4 | [stablyai/orca](https://github.com/stablyai/orca) | TypeScript | +12.7k | 47,494 | 并行 agent 的 ADE |
| 5 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | JavaScript | +11.7k | 104,783 | 让 agent 按 YAGNI 思考 |
| 6 | [microsoft/AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners) | Jupyter | +10.9k | 65,219 | 微软 12 周 AI 入门课 |
| 7 | [earendil-works/pi](https://github.com/earendil-works/pi) | TypeScript | +10.7k | 92,458 | 统一 LLM API + coding CLI |
| 8 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | +9.8k | 168,675 | 给 LLM 的网页上下文 API |
| 9 | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | +9.3k | 72,567 | 免费让 agent 读全网内容 |
| 10 | [obra/superpowers](https://github.com/obra/superpowers) | Shell | +8.8k | 273,256 | Agentic skills + 开发方法论 |
| 11 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | +8.6k | 232,073 | Nous 的可成长 agent |
| 12 | [public-apis/public-apis](https://github.com/public-apis/public-apis) | Python | +8.3k | 463,277 | 免费 API 大列表 |
| 13 | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | Shell | +8.2k | 145,999 | 角色化「数字团队」agents |
| 14 | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | +8.0k | 107,544 | 代码/文档转知识图谱 |
| 15 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | JavaScript | +7.7k | 77,439 | 反 AI slop 的品味 skill |
| 16 | [usestrix/strix](https://github.com/usestrix/strix) | Python | +7.5k | 54,289 | AI 应用安全扫描 |
| 17 | [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | Markdown | +7.2k | 540,568 | 从零实现经典系统 |
| 18 | [lyogavin/airllm](https://github.com/lyogavin/airllm) | Jupyter | +7.0k | 31,484 | 4GB 显存跑 70B |
| 19 | [herdrdev/herdr](https://github.com/herdrdev/herdr) | Rust | +7.0k | 30,074 | coding agent 的 runtime |
| 20 | [anomalyco/opencode](https://github.com/anomalyco/opencode) | TypeScript | +6.9k | 198,505 | 开源 coding agent |

## GitHub 官方月榜（本月新增 stars，采集时页面）

官方月榜与 GitStarClub 有明显分叉：`mattpocock/skills` 以 **+45,839** 排第一；中文书 [`bojieli/ai-agent-book`](https://github.com/bojieli/ai-agent-book)（+37,085）进入第二。

| 排名 | 仓库 | 本月新增 | 实时 stars |
| ---: | --- | ---: | ---: |
| 1 | [mattpocock/skills](https://github.com/mattpocock/skills) | +45,839 | 220,446 |
| 2 | [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | +37,085 | 38,578 |
| 3 | [diegosouzapw/OmniRoute](https://github.com/diegosouzapw/OmniRoute) | +31,675 | 49,875 |
| 4 | [stablyai/orca](https://github.com/stablyai/orca) | +26,504 | 47,494 |
| 5 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | +21,062 | 82,696 |
| 6 | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | +20,926 | 21,536 |
| 7 | [earendil-works/pi](https://github.com/earendil-works/pi) | +20,481 | 92,458 |
| 8 | [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | +17,807 | 26,038 |
| 9 | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | +14,015 | 25,578 |
| 10 | [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | +13,818 | 22,576 |

`ayghri/i-have-adhd` 是相对增速样本：本月新增约占当前总 stars 的 **97%**。

## 本周 GitHub Trending（绝对新增）

| 排名 | 仓库 | 本周新增 | 实时 stars | 一句话 |
| ---: | --- | ---: | ---: | --- |
| 1 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | +16,260 | 20,788 | Claude Code 编辑级 HTML/SVG 图表 |
| 2 | [semantica-agi/semantica](https://github.com/semantica-agi/semantica) | +4,746 | 8,622 | 图原生上下文与可追责 AI 基建 |
| 3 | [PrimeIntellect-ai/prime-agent](https://github.com/PrimeIntellect-ai/prime-agent) | +4,328 | 16,948 | 自改进 RLM coding agent |
| 4 | [cactus-compute/needle](https://github.com/cactus-compute/needle) | +3,627 | 7,167 | 14MB 端侧基座模型 |
| 5 | [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | +3,389 | 22,667 | 团队级 Agent Memory |
| 6 | [unslothai/unsloth](https://github.com/unslothai/unsloth) | +3,329 | 73,267 | 本地训练/运行 LLM |
| 7 | [macro-inc/macro](https://github.com/macro-inc/macro) | +2,724 | 3,570 | 带共享 AI 记忆的团队工作区 |
| 8 | [anthropics/skills](https://github.com/anthropics/skills) | +2,714 | — | Anthropic 官方 Agent Skills |
| 9 | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | +2,575 | 88,073 | 生产级工程 skills |

`diagram-design` 本周新增约占其总 stars 的 **78%**，是周维度相对增速最猛的项目之一。

## 今日 GitHub Trending

| 排名 | 仓库 | 今日新增 | 实时 stars | 一句话 |
| ---: | --- | ---: | ---: | --- |
| 1 | [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | +1,189 | 106,292 | AI 一键生成短视频 |
| 2 | [cordiverse/cordis](https://github.com/cordiverse/cordis) | +957 | 5,664 | DeepSeek Harness 的插件内核 |
| 3 | [usestrix/strix](https://github.com/usestrix/strix) | +598 | 54,289 | AI 应用安全扫描 |
| 4 | [agalwood/Motrix](https://github.com/agalwood/Motrix) | +344 | 53,143 | 全功能下载器 |
| 5 | [santifer/career-ops](https://github.com/santifer/career-ops) | +218 | 64,774 | 本地 AI 求职流水线 |
| 6 | [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory) | +207 | 2,154 | 跨 vendor coding agent 记忆 |
| 7 | [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | +198 | 28,496 | 817 条结构化安全 skills |
| 8 | [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | +198 | 32,345 | 按硬件匹配可运行模型 |
| 9 | [immich-app/immich](https://github.com/immich-app/immich) | +175 | 111,226 | 自托管相册 |
| 10 | [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | +120 | 25,979 | Rust 交易引擎 |
| 11 | [jundot/omlx](https://github.com/jundot/omlx) | +78 | 19,026 | Apple Silicon LLM 推理服务 |

## Trending8 昨日（2026-08-17）纯 star 增量

这是最接近「昨天谁涨得最快」的口径。`chopratejas/headroom` 在 GitHub 上重定向到 [`headroomlabs-ai/headroom`](https://github.com/headroomlabs-ai/headroom)。

| 排名 | 仓库 | 昨日新增 |
| ---: | --- | ---: |
| 1 | deepseek-ai/deepseek-harness | +18,017 |
| 2 | headroomlabs-ai/headroom | +2,769 |
| 3 | langchain-ai/deepagents | +2,484 |
| 4 | Stirling-Tools/Stirling-PDF | +2,260 |
| 5 | public-apis/public-apis | +1,568 |
| 6 | xai-org/x-algorithm | +1,446 |
| 7 | safishamsi/graphify | +902 |
| 8 | Lum1104/Understand-Anything | +883 |
| 9 | usestrix/strix | +687 |
| 10 | DietrichGebert/ponytail | +655 |

Harness 单日增量是第二名的 **6.5 倍**。

## 趋势判断

1. **主线是 Agent 运行时，而不是模型本身。** Harness、Skills、Gateway、Memory、并行编排占满月榜。
2. **Skills 已经从「提示词片段」变成独立品类。** `mattpocock/skills`、`obra/superpowers`、`addyosmani/agent-skills`、`Nutlope/hallmark`、`Leonxlnx/taste-skill`、`ayghri/i-have-adhd` 同时在涨。
3. **中文内容也能打进全球月榜。** `bojieli/ai-agent-book` 本月 +3.7 万；`harry0703/MoneyPrinterTurbo` 占据今日官方日榜第一。
4. **看增速不要只看 GitHub Trending。** 官方日/周榜适合发现「此刻页面上的热度」；GitStarClub / Trending8 更接近「谁在涨 stars」。两者一起用才能避免漏掉 harness 这种断层级项目。

## 文件

- [`../data/snapshot-2026-08-18.json`](../data/snapshot-2026-08-18.json)：完整榜单 + 各仓库实时元数据
- 本报告：人类可读摘要
