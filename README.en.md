[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **logan** · Program: Cohort 4 (LSY-04) (`LSY04-E17`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# AI Research Compute Scaling & Stopping-Rule Skill

A reproducible workflow-audit skill (`skils/SKILL.md` + `evo_platform/` + `config/` + `data/`) that fixes the model, task suite, and rule-based grader while scaling inference compute budget from B0 to B4. It quantifies marginal quality gain per unit token cost, determines the optimal stopping tier at a frozen threshold (θ=0.02), and validates the cost-accuracy trade-off on holdout evaluation sets.

## Key Highlights

- Scans discrete compute tiers (B0–B4) under fixed model and workflow definitions (`config/study_config.json`, `frozen_baseline.json`).
- Combines deterministic rule-based grading with real token-cost telemetry and holdout verification (`data/evalset_t1..t3.json`).
- Includes EVO platform execution scripts, upload instructions, and recorded run manifests (`evo_platform/`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Sub-module Entrypoints

- [`skils/SKILL.md`](skils/SKILL.md)

### Top-Level Files & Directories

- `config/`
- `data/`
- `evo_platform/`
- `evo_workspace/`
- `reports/`
- `runs/`
- `scripts/`
- `skils/`
- `src/`
- `templates/`
- `tests/`
- `.gitignore`
- `CHANGELOG.md`
- `LICENSE`
- `README.en.md`
- `README.md`
- `SKILL.md`
- `成果说明.md`
- `提交速查卡.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: Frozen evaluation task suites (`data/evalset_t1.json`–`t3.json`, `real_snapshot.json`) and live LLM gateway usage logs collected via user-supplied PandaAI/llmx credentials.
- **Assumptions**: Deterministic rule graders reflect task research quality and token pricing proxies marginal compute cost consistently across budget tiers.
- **Parameters**: Budget tiers (B0–B4), marginal gain stopping threshold (θ=0.02), model gateway settings, and evaluation split definitions.
- **Limitations**: Stopping thresholds calibrated on one model family or task distribution may shift when underlying LLM capabilities or pricing change.
- **Risk Boundary**: Research workflow cost-benefit auditing tool only; never stores API credentials in the repository and makes no trading recommendations.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **logan** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
