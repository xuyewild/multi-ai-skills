# 按难度选模型

目的：把订阅额度花在真正难的地方。高档模型用在设计，低档模型做整理和核对。

## 打分

每个能单独验收的工作单元打一次分：

| 项 | 范围 | 看什么 |
|---|---|---|
| N 原创性 | 0–4 | 0 照抄整理；4 从零设计核心内容 |
| K 条件耦合 | 0–4 | 要同时满足的规则、上下游约束有多少 |
| A 不确定性 | 0–3 | 需求、事实、平台行为有多少不清楚 |
| F 返工代价 | 0–3 | 错了要浪费多少钱和时间，会不会连累下游 |
| E 方案清晰度 | 0–3 | 有没有现成方案、模板、例子 |

`S = 2N + 2K + A + F − 2E`

## 派档（Claude Code 子 agent 为例）

| S | 档位 | 模型 · 思考 | 典型活 |
|---|---|---|---|
| — | 脚本 | 不用模型 | 哈希、格式校验、文件比对 |
| ≤ 1 | tier-light | Haiku · low | 提取清单、去重、词表扫描、复核前的机械核对 |
| 2–7 | tier-standard | Sonnet · medium | 常规写作、普通编译 |
| 8–12 | tier-complex | Sonnet · high | 方案已定、条件很多的编译 |
| 13–17 | tier-design | Opus · medium | 核心剧情、人物、关键镜头设计 |
| ≥ 18 | tier-deep | Opus · high（可到 xhigh/max） | 已定位的重大疑难 |

`templates/tier-agents/` 里有这五个子 agent 的定义文件，放进项目的 `.claude/agents/` 就能用。

## 派档（T3 Code：Antigravity / Gemini 总控 + Codex 执行为例）

在 T3 Code 里同时挂了 Antigravity（Gemini）和 Codex 时，可以让 **Gemini 坐镇大面把关、Codex 干具体执行活**，并用 `delegate_task` 在派单时直接指定每个单元的模型与思考强度：

| S | 档位 | T3 路由（Provider · 模型 · 思考） | 典型活 |
|---|---|---|---|
| — | 脚本 | 不用模型（本地脚本） | 哈希、格式校验、文件比对、批量整理 |
| ≤ 1 | tier-light | `codex` · `gpt-6.2-sol` · `low` | 清单提取、去重、单点微调、复核前机械核对 |
| 2–7 | tier-standard | `codex` · `gpt-6.2-sol` · `medium` | 方案已定的常规编码、组件开发、普通脚本 |
| 8–12 | tier-complex | `codex` · `gpt-6.2-sol` · `high` | 多文件联动重构、复杂状态/接口、强约束实现 |
| 13–17 | tier-design | 总控 `antigravity` · `Orchestrator (Neon)`（或 `gemini-4-neon` · `medium`/`high`） | 核心架构、视觉/审美把关、剧情/分镜决策、跨单元验收 |
| ≥ 18 | tier-deep | 工程疑难 `codex` · `gpt-6.2-sol` · `xhigh`；架构/创作疑难 `antigravity` · `gemini-4-carbon` · `high` 或 `gemini-4-neon` · `xhigh` | 已定位、排除非推理原因后的重大疑难 |

T3 Code 实战补充：

- **默认总控选 `Orchestrator (Neon)`**：会话内自动把高难规划留给 Neon、常规轻步骤下放给 Hydrogen，比全程锁死 `high` 省额度。
- **主线程动态调档**：遇到明确需要升降强度的阶段，总控可通过 `t3_thread_configure` 调整本线程模型或思考强度；派子任务一律在 `delegate_task` 的 `target.options` 中显式写入 `reasoningEffort` / `thought_level`。
- **额度池隔离**：本地独立 `claudeAgent`（Claude Code）未认证前，不要通过 `antigravity` 通道调用 Claude 复审（会扣 Google Antigravity 共享额度池），改派独立上下文的 `codex` 复核。
- **防长线程滚雪球**：主线程累计超过约 400–600 items 或走完一个大阶段时，把当前状态写回项目记忆文件后开新线程接力，避免每轮携带数千条历史上下文重复烧额度。

## 几条经验

- **核心创作直接给高档**，不必先让低档失败一次。
- **方案已定、编译复杂的给 tier-complex**，不要再找 Opus 重新设计一遍。
- **工具问题不升档**：文件缺失、路径错、权限、平台报错、生成随机偏差，先查原因。
- **长不等于难**：大量简单内容切块交低档。
- **同一问题最多一次有实质变化的定向修改**，还不过就重新判断原因或换档，不盲目重跑。推理返工和付费生成重试分开计。
- **用 xhigh / max 前先写清楚**：难题是什么、排除了哪些非推理原因、为什么值得、完成条件。同一时间最多一个这样的单元。

## 记录与核实

每次委派留一行：`单元｜S｜档位｜理由`。

模型自己说“我是 Opus”不算证据，以界面显示为准；看不到就写“未核实”。

以下环境变量会把所有子 agent 悄悄统一成同一个模型，用分档时都不要设：`CLAUDE_CODE_SUBAGENT_MODEL`、`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`、`CLAUDE_CODE_EFFORT_LEVEL`。
