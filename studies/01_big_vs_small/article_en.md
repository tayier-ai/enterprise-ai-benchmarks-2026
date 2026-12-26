# Do You Actually Need a Big AI Model for Real Back-Office and Front-Office Work?

> ### TL;DR (for business leaders & engineering teams)
> - **Paying 5× to 9× more rarely buys better enterprise execution:** across real back-office (invoices, scans, privacy) and front-office (500-action tool routing) benchmarks, modern small models **match or beat** larger, pricier tiers with **zero dangerous errors**.
> - **Two measured proofs:** `GPT-5.4 Nano` hits **`90%`** at **`$0.14 / 1,000` actions** while `GPT-5.4 Mini` scores **`80%`** at **`$0.49`** (**`3.5×` pricier**). `Gemini 3.5 Flash-Lite` ties `Gemini 3.7 Flash` (`90%`) while being **`5.7×` cheaper** and **`2.9×` faster**.
> - **For sensitive data:** a small local CPU encoder reaches **`95.3%` F1** (FR/EN/ZH) at **`$0` API cost**, keeping private data completely offline.

---

## 1. Why we skip video-game demos

Every new model launch floods the web with bouncing balls, SVG bikes, and puzzle demos. Entertaining — yet useless for answering the three questions enterprises actually care about:

- **Back-Office:** *Can it read real invoices and scans with zero math errors and keep personal or salary data offline?*
- **Front-Office:** *When facing hundreds of business actions, does it pick the right one without triggering a dangerous write?*
- **Unit Economics:** *What do `1,000` complete tasks actually cost?*

We evaluated **larger/pricier models against small/MoE models** on those exact workflows (`T = 0.0`, zero mocks).

---

## 2. Measured results: Front-Office & Back-Office

![Big expensive models vs small economic models on real enterprise work](media/01_grands_vs_petits_entreprise_v1.png)

### Test 1 — Front/Back-Office: 500-action business catalog (`0` dangerous errors across all models)

| Model (`T = 0.0`, routed `500` tools) | Tier | Accuracy | Dangerous errors | Median latency | Cost / **`1,000` actions** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`google/gemini-3.5-flash-lite`** | Small / Fast | **`90.0%`** | **`0`** | **`1.28 s`** | **`$0.22`** |
| **`openai/gpt-5.4-nano`** | Small / Budget | **`90.0%`** | **`0`** | **`1.26 s`** | **`$0.14`** |
| **`google/gemini-3.7-flash`** | Larger / Pricier | **`90.0%`** | **`0`** | `3.71 s` | `$1.24` *(`5.7×` pricier)* |
| **`qwen/qwen4-35b-a3b`** | MoE (`3B` active) | `80.0%` | **`0`** | `1.49 s` | **`$0.05`** |
| **`anthropic/claude-haiku-5.5`** | Compact | `80.0%` | **`0`** | `2.00 s` | `$0.24` |
| **`openai/gpt-5.4-mini`** | Mid / Pricier | `80.0%` | **`0`** | `1.45 s` | `$0.49` *(`3.5×` pricier)* |

### Test 2 — Back-Office Documents: HD invoices & multi-column PDFs

| Model (`T = 0.0`, ZDR) | Architecture | Numbers & names accuracy | Avg latency | Output tokens | Cost / **`1,000` docs** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`google/gemma-4-31b-it`** | Dense `31B` (open) | **`100.0%`** | `1.70 s` | **`263`** | **`$0.11`** |
| **`qwen/qwen4-35b-a3b`** | MoE (`3B` / `35B`) | **`100.0%`** | **`1.48 s`** | `320` | `$0.25` |
| **`deepseek/deepseek-v4.1-flash-1214`** | Reasoning MoE | **`100.0%`** | `2.62 s` | `791` *(verbose)* | `$0.31` |
| **`google/gemini-3.5-flash-lite`** | Cloud Multimodal | **`100.0%`** | `1.51 s` | `266` | `$1.00` |

### Test 3 — Local Privacy Redaction (100% offline CPU, `$0` API)

| Local Engine (20 FR / EN / ZH + salary/NDA traps) | Recall / F1 | Median CPU | RAM | Disk |
| :--- | :---: | :---: | :---: | :---: |
| **Regex rules alone** | `34.4%` / `51.2%` | **`0.06 ms`** | **`22 MB`** | **`0 MB`** |
| **Multilingual ONNX encoder (`nym-pii` `q4`)** | **`93.8%`** / **`95.3%`** | `69.9 ms` | **`236 MB`** | **`186 MB`** |
| **EU ONNX encoder (`eu-pii`) + access gate** | **`93.8%`** / **`95.3%`** | **`27.5 ms`** | `477 MB` | `294 MB` |
| **Zero-Shot (`GLiNER` FP32 — INT8 broken)** | `87.5%` / `88.9%` | `71.9 ms` | `1,706 MB` | `1,104 MB` |

---

## 3. Why bigger models often lose on unit economics

1. **More expensive often means slower and chattier:**
   - `Gemini 3.7 Flash` costs **`5.7×` more** and runs **`2.9×` slower** (`3.71 s` vs `1.28 s`) than `Gemini 3.5 Flash-Lite` for the exact same `90%` score.
   - On document extraction, reasoning-tuned `DeepSeek V4.1 Flash` emits **`791` output tokens** (vs `263` for `Gemma 4 31B`), doubling latency with zero gain in numeric accuracy.
2. **Guardrails beat parameter count:**
   - No raw model handles hidden PDF text injections, local PII privacy, or exact regulatory codes on its own.
   - With proper scoping around the model and local processing where privacy matters, **under `$0.25` per `1,000` complete actions** covers most day-to-day SME and enterprise workflows.
3. **Where big models still earn their keep:**
   - As a **rare escalation path** (complex legal reasoning or ambiguous multi-document synthesis) — not for the `80–90%` of daily repetitive operations.

---

## 4. Methodology note & open invitation

- **Conditions:** `temperature = 0.0`, zero mocks, *Zero Data Retention* (`ZDR`) for visual calls, costs normalized per **`1,000` complete actions or documents** (never isolated token rates).
- **What stays private:** internal orchestration code, system prompts, and deployment configurations are intentionally kept private — sharing verifiable outcomes without exposing proprietary blueprints.
- **Let's connect:**
  - *AI labs & hiring teams:* I regularly evaluate new model releases on practical back-office and front-office tasks — happy to benchmark your upcoming release.
  - *Business leaders & product teams:* curious whether a small model fits your real documents and workflows before committing to heavy cloud spend? Reach out anytime.

---

⬅️ — | [🏠 Back to Hub](../../README.md) | [Next Study ➡️](../02_facturx_500_tools/article_en.md)
