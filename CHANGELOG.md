# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),

## [1.0.0] - 2026-12-18

> 仓库首发版本 1.0.0；各技能文件带独立语义化版本（见各 SKILL.md frontmatter）。

### Added

- `qd-harness-run-health-check` v1.1.0：四步全只读健康检查（定时任务存活 / 台账活跃度 / 停滞告警汇总 / 遥测连续性），含面板健康验证法（宿主实时直读判定、静态导出物陷阱、curl 302/200 验证）与全簿状态分布统计口径（按 to_status）。
- `qd-harness-stale-ticket-triage` v1.1.0：停滞告警定性（并入母单假停滞识别）、验收签字关单、状态流转硬闸门路径（registered 先认领、blocked 先解阻、done 终态不可回退以追加注记纠正）、`--parent` 归入盲区（仅查主账）、全簿对账批量清点（排除簿记事件、证据源性价比、抽样回源、append-only sha256 对账）。
- `qd-harness-dispatch-trial-analysis` v1.0.1：派单引擎试运行窗口逐单回源对照分析流程。
