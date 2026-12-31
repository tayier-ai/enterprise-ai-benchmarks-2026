# Detached MCP Server Benchmark: GPT-6.3 Astra vs Opus 5.6 vs Qwen4 vs Gemma 4

*Originally published on [tayier-ia.fr](https://tayier-ia.fr) · Full telemetry & tables on [GitHub](https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/tree/main/studies/51_detached_mcp_277x_cost)*

**LinkedIn Cover Image (`1200×627`):** `media/thumb_51_en_linkedin_1200x627.png`

---

## Introduction (Day 3 Deep-Dive)

Tools built inside an IDE enjoy an invisible crutch: full developer conversation memory. We cut that memory completely (`T = 0.0`, zero history) across our **112-tool** server with 2 flagships and 2 small models (`$1.97` total study cost).

## 1. Detached Leaderboard & The `277×` Cost Gap

- **`GPT-6.3 Astra` (`8/8`, `64.1s`, `$293.04/1k`)** clearly outperforms `Claude Opus 5.6` (`7/8`, `118.1s`, `$684.51/1k`).
- **`Qwen4 35B-A3B` (`$2.47/1k` avg, `$1.87/1k` on Task 1)** matches flagships on structured workflows at **`277×`–`282×` lower cost**.
- **`Gemma 4 31B` (`15.6s`, `$5.17/1k`)** runs `7.6×` faster than Opus and reaches `100% PASS` once tool contracts are made explicit.

*(Insert charts `media/01_v12_en_desktop.png` and `media/02_latence_moyenne_en_desktop.png`)*

## 2. Three Silent Bugs Uncovered Outside the IDE

1. **Silent JS crash on missing optional `lat` field** → fixed via tolerant server-side parsing.
2. **False-positive `4/4 PASS` accepting skeleton placeholders** → blocked permanently via deterministic `PLACEHOLDER_NOT_REPLACED` gate.
3. **Over-broad regex warnings** → tightened and unit-tested.
