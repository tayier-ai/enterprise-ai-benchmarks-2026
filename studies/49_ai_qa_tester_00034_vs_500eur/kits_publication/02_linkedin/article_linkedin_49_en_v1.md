# €500/Day Manual QA vs a $0.00034 Small LLM: Complete 3-Level Field Study

*Originally published on [tayier-ia.fr](https://tayier-ia.fr) · Full telemetry & charts on [GitHub](https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/tree/main/studies/49_ai_qa_tester_00034_vs_500eur)*

**LinkedIn Cover Image (`1200×627`):** `media/thumb_49_en_linkedin_1200x627.png`

---

## Introduction (Day 3 Deep-Dive)

Desktop apps routinely pass 100% of unit tests while failing when a customer double-clicks the installer (missing backend sidecar, broken relative URL resolution, UI choke on real `.xlsx` / `.pdf` files). We put **7 small LLMs** behind our 3-in-1 synthetic human validator (`T = 0.0`, total run cost `$0.00449`).

## 1. Leaderboard & The Level 3 Failure Split

- **All 7 models scored `6/6` on Levels 1 & 2** (tool selection + real execution on broken vs fixed builds opening 7 file formats).
- **3 first-pass champions (`9/9`):** `Gemini 3.5 Flash-Lite` (`9.83/10`, `$0.00034`, `1.46s`), `Gemma 4 31B` (`9.81/10`, `$0.00044`, `1.62s`), and `GPT-5.4 Nano` (`9.65/10`, `$0.00104`).
- **4 models dropped to `0/3` on Level 3 under `max_tokens=900`:** `Mistral 5 Nano` and `Qwen4` exhausted internal thinking tokens (empty string), while `DeepSeek V4.1 Flash` and `Claude Haiku 5.5` truncated mid-JSON.

*(Insert charts `media/01_podium_art49_en_v2.png` and `media/02_matrice_art49_en_v2.png`)*

## 2. Retest Proof at `2,048` Tokens & 3 Monday-Morning Rules

Raising `max_tokens` from `900` to `2,048` moved **all 4 failing models immediately from `0.0/3.0` to `3.0/3.0`**.

1. Never cap reasoning-capable small models below `1,000` output tokens on strict JSON (`>= 2,048`).
2. Keep Playwright and packaging probes deterministic; assign orchestration/diagnosis to `$0.0004` models.
3. Always verify compiled desktop origins outside your IDE before release.
