---
name: skill-lsy-e17-ai-research-compute-scaling
description: Measure marginal accuracy gains versus token compute costs across inference budget tiers (B0-B4) under a frozen AI research workflow and validate stopping rules on holdout sets. Use when auditing whether extra AI research compute is cost-effective.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-lsy-e17-ai-research-compute-scaling
  repository_url: https://github.com/quantskills/skill-lsy-e17-ai-research-compute-scaling
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / logan
  catalog:
    category: "07"
    subcategory: 07.workflow-audit
  workflow:
    primary_stage: evaluation
    workflow_stages:
    - evaluation
    - reporting
  tags:
  - compute-scaling
  - llm-evaluation
  - stopping-rule
  - evo
  - cost-benefit
  requires: []
  summary_zh: 在固定 AI 研究工作流下分档扫描 B0-B4 计算预算的边际收益与真实 token 成本，并在留出集验证停止阈值。
  summary_en: Evaluates marginal quality gains vs. token costs across compute budget tiers (B0-B4) and validates stopping rules on holdout tasks.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# AI研究追加计算是否物有所值 (`skill-lsy-e17-ai-research-compute-scaling`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LSY-04` · 任务编号：`LSY04-E17` · 成员作者：**logan**

## 定位与适用场景

- **中文简介**：在固定 AI 研究工作流下分档扫描 B0-B4 计算预算的边际收益与真实 token 成本，并在留出集验证停止阈值。
- **English Summary**: Evaluates marginal quality gains vs. token costs across compute budget tiers (B0-B4) and validates stopping rules on holdout tasks.
- **触发与适用场景**：Measure marginal accuracy gains versus token compute costs across inference budget tiers (B0-B4) under a frozen AI research workflow and validate stopping rules on holdout sets. Use when auditing whether extra AI research compute is cost-effective.

## 仓库入口与结构

本仓库包含以下子模块/执行说明，运行时请以本根目录声明为统一入口并按需加载对应子说明：

- [`skils/SKILL.md`](skils/SKILL.md)

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)
- [`成果说明.md`](成果说明.md)

主要目录：`config/`、`data/`、`evo_platform/`、`evo_workspace/`、`reports/`、`runs/`、`scripts/`、`skils/`、`src/`、`templates/`、`tests/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `SKILL.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `SKILL.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `SKILL.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `SKILL.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `SKILL.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：Frozen evaluation task suites (`data/evalset_t1.json`–`t3.json`, `real_snapshot.json`) and live LLM gateway usage logs collected via user-supplied PandaAI/llmx credentials.
- **核心假设（Assumptions）**：Deterministic rule graders reflect task research quality and token pricing proxies marginal compute cost consistently across budget tiers.
- **关键参数（Parameters）**：Budget tiers (B0–B4), marginal gain stopping threshold (θ=0.02), model gateway settings, and evaluation split definitions.
- **适用限制（Limitations）**：Stopping thresholds calibrated on one model family or task distribution may shift when underlying LLM capabilities or pricing change.
- **风险边界（Risk Boundary）**：Research workflow cost-benefit auditing tool only; never stores API credentials in the repository and makes no trading recommendations.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **logan** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)
