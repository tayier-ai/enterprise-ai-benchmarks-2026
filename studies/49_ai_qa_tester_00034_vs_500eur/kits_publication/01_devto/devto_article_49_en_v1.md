---
title: "Replace a €500/Day QA Tester With AI at $0.00034? 7 Small LLMs Tested Live"
published: false
description: "3-level desktop/web QA benchmark across 7 real file formats: 3 winners hit 9/9 from $0.00034 while 4 models silently truncated at 900 tokens."
tags: ai, testing, llm, automation
cover_image: "https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/thumb_49_en_devto_1000x420.png"
canonical_url: "https://tayier-ia.fr"
---

# Can a $0.00034 Small LLM Replace a €500/Day Manual QA Tester? 7 Models Tested Across 3 Levels on a Desktop App

**Opening Paradox:** Engineering teams routinely spend €400–€600/day on manual QA before shipping a desktop + web product. In our live field benchmark, **7 small LLMs orchestrated our 3-in-1 synthetic human validator for a combined total cost of $0.00449** — yet **4 of the 7 failed the final step**, not because they lacked reasoning, but because a `900`-token output cap truncated or starved their JSON repair report.

![Benchmark chart](https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/01_v12_en_desktop.png)


> **Author & Methodology:** Independent benchmark by **Tayier AI** ([tayier-ia.fr](https://tayier-ia.fr) · [github.com/tayier-ai](https://github.com/tayier-ai)). All calls ran live at `temperature=0.0` with raw outputs archived.

---

## 1. The 3-Level Benchmark Protocol

1. **Level 1 — MCP Tool Discovery & Call (`3.0 pts`):** Given real JSON tool schemas, the model must select `detachment_run_role_mission`, target role `HUM-05-synthetic-human-3in1-tester`, and attach both probes (`desktop_packaging_and_backend_startup_probe` and `synthetic_human_ui_click_and_file_probe`).
2. **Level 2 — Real End-to-End Orchestration (`3.0 pts`):** The runner executes the validator against (a) a broken desktop build missing its sidecar and `API_BASE` resolution (must return `FAIL` with `2` `P0` findings) and (b) the fixed app opening **7 real user files** (`.xlsx`, `.csv`, `.pdf`, `.docx`, `.eml`, `.zip`, `.json`, must return `PASS`).
3. **Level 3 — Actionable AI Repair Report (`3.0 pts`):** Given the raw `P0` findings, the model must emit strict JSON identifying `main.rs`, `client49.ts`, concrete fixes, and `release_ready_before_fix: false`.
4. **Cost / Latency Efficiency (`1.0 pt`):** Pure `/10` scoring with zero artificial bonus.

---

## 2. Leaderboard Across All 7 Small Models

![7 Small Models Leaderboard](https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/01_podium_art49_en_v2.png)

| Rank | Model | Region / Arch | L1 (`/3`) | L2 (`/3`) | L3 (`/3`) | Total Cost | Avg Latency | Score (`/10`) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **Gemini 3.5 Flash-Lite** | US · Flash-Lite | `3.0` | `3.0` | `3.0` | **`$0.00034`** | **`1.46 s`** | **`9.83`** |
| **2** | **Gemma 4 31B** | Open-Weights · Dense | `3.0` | `3.0` | `3.0` | `$0.00044` | `1.62 s` | **`9.81`** |
| **3** | **GPT-5.4 Nano** | US · Nano | `3.0` | `3.0` | `3.0` | `$0.00104` | `2.70 s` | **`9.65`** |
| **4** | **Mistral 5 Nano** | EU · Dense | `3.0` | `3.0` | `0.0` | `$0.00033` | `3.75 s` | `6.61` |
| **5** | **DeepSeek V4.1 Flash** | CN · MoE | `3.0` | `3.0` | `0.0` | `$0.00080` | `3.52 s` | `6.59` |
| **6** | **Claude Haiku 5.5** | US · Haiku | `3.0` | `3.0` | `0.0` | `$0.00096` | `4.09 s` | `6.52` |
| **7** | **Qwen4 35B-A3B** | CN · MoE 3B active | `3.0` | `3.0` | `0.0` | `$0.00058` | `5.11 s` | `6.45` |

![3-Level Pass Matrix](https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/02_matrice_art49_en_v2.png)

![Cost vs Latency](https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/03_cout_latence_art49_en_v2.png)

---

## 3. Technical Failure Autopsy (Observed Raw Outputs)

All **7 models scored `6/6` on Levels 1 & 2**. Every failure occurred in **Level 3** under `max_tokens=900`:
- **Thinking-budget starvation (`Mistral 5 Nano`, `Qwen4 35B-A3B`):** Both returned an empty string (`RAW_N3: ''`) after consuming the 900-token budget on internal reasoning.
- **Verbose JSON truncation (`DeepSeek V4.1 Flash`, `Claude Haiku 5.5`):** Both wrote multi-sentence explanations inside `root_causes`, causing their JSON to cut off mid-stream before the closing `}`.
- **Concise winners (`Gemini 3.5 Flash-Lite`, `Gemma 4 31B`, `GPT-5.4 Nano`):** Emitted clean, complete JSON in `1.49 s`–`3.21 s` with exact file targets.

### Before / After Re-Test (`max_tokens = 900` ➔ `2048` + conciseness)

Re-running the 4 failing models with `max_tokens = 2048` raised all four from `0.0/3.0` to **`3.0/3.0`**:
- **Qwen4 35B-A3B:** `0.0 -> 3.0/3.0` (`260` out tokens, `$0.00010`, `3.78 s`)
- **Mistral 5 Nano:** `0.0 -> 3.0/3.0` (`802` out tokens, `$0.00017`, `4.56 s`)
- **DeepSeek V4.1 Flash:** `0.0 -> 3.0/3.0` (`366` out tokens, `$0.00019`, `2.86 s`)
- **Claude Haiku 5.5:** `0.0 -> 3.0/3.0` (`635` out tokens, `$0.00036`, `4.32 s`)

---

## 4. Three "Monday Morning" Engineering Rules

1. **Never cap reasoning-capable small models at `<= 900` output tokens:** set `max_tokens >= 2048` or disable reasoning overhead on structured JSON extraction steps.
2. **Keep Playwright & packaging probes 100% deterministic:** let the validator emit typed `P0`/`P1` findings; use `Gemini 3.5 Flash-Lite` or `Gemma 4 31B` (`<$0.0005`/run) strictly for orchestration and repair synthesis.
3. **Validate packaged desktop origins outside the IDE:** localhost green tests do not catch missing sidecars or `tauri.localhost` relative API failures.

---

**Full GitHub repository (raw metrics & `T = 0.0` protocol):** [https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/blob/main/studies/49_ai_qa_tester_00034_vs_500eur/article_49_en_v1.md](https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/blob/main/studies/49_ai_qa_tester_00034_vs_500eur/article_49_en_v1.md)

