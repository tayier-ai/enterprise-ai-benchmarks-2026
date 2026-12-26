# Filtering Confidential Data Locally on CPU & Testing Outside the IDE: 3 ONNX Engines and 2 Blind Small Models

![Recall matrix by category and false positives across 20 trap cases](media/01_matrice_recall_fp_v1.png)

> ### TL;DR (for business leaders, zero jargon)
> - **Simple regex rules miss `65.6%` of personal data** (`34.4%` recall): great for IBANs, credit cards, and API keys (`0.06 ms`), blind to names, addresses, and multilingual FR/EN/ZH text.
> - **A compact local CPU encoder (no GPU, zero bytes leaving the server) reaches `95.3%` F1** at **`$0` API cost** in **`186 MB` disk / `236 MB` RAM** — while `GLiNER INT8` collapses (`0.999 ➔ 0.00`) and needs `1.7 GB` RAM in FP32.
> - **Then tested blind outside the IDE with 2 small models:** it caught `3` real flaws (including a **`24.5 s`** blocking healthcheck cut down to **`0.3 ms`**) and lifted both **`qwen4-35b-a3b`** (`$0.090 / 1k` actions) and **`gemma-4-31b-it`** (`$0.149 / 1k`) to **`10/10` (`100%`)**.

---

## Part 1 — 3 Local CPU ONNX Engines on 20 Trap Cases (FR / EN / ZH + Salary/NDA)

| Engine (100% local CPU) | Recall | Structured | FR | EN | ZH | Biz Secrets (Span / Gate) | FP | **F1** | **p50 CPU** | RAM | Disk | **Score `/10`** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`nym-pii-multilingual-ONNX` (`q4`)** | **`93.8%`** | **`100%`** | **`100%`** | **`100%`** | **`100%`** | `0%` / — | `1` | **`95.3%`** | `69.9 ms` | **`236 MB`** | **`186 MB`** | **`9.36 / 10`** |
| **`eu-pii-multilang-v3` + Gatekeeper** | **`93.8%`** | **`100%`** | **`100%`** | `87.5%` | **`100%`** | `50%` / **`100%`** | `1` | **`95.3%`** | **`27.5 ms`** | `477 MB` | `294 MB` | **`9.36 / 10`** |
| **`GLiNER` ONNX (`model.onnx` FP32)** | `87.5%` | `83.3%` | **`100%`** | **`100%`** | `66.7%` | **`100%`** / — | `3` | `88.9%` | `71.9 ms` | `1,706 MB` | `1,104 MB` | `7.25 / 10` |
| **Baseline 30%** *(Regex + Checksums)* | `34.4%` | `83.3%` | `28.6%` | `25.0%` | `22.2%` | `0%` / — | **`0`** | `51.2%` | **`0.06 ms`** | **`22 MB`** | **`0 MB`** | `7.07 / 10` |

![CPU speed vs F1 reliability podium, RAM and disk](media/02_podium_vitesse_f1_v1.png)

### 3 key takeaways
1. **Hidden `GLiNER INT8` collapse:** `model_int8.onnx` drops from `0.999` to `0.00` on a simple French person name, forcing a `1.1 GB` disk / `1.7 GB` RAM FP32 fallback (`66.7%` on Chinese).
2. **Why a 3-layer local design wins:** **deterministic rules** (IBAN/card/API keys + technical-code allowlist) + **compact `186 MB` ONNX encoder** (`100%` FR/EN/ZH) + **local access-level gate** (`restricted` on salary/NDA/margin across FR/EN/ZH).
3. **Neutralizing `"stock Lyon"` false positive:** handled cleanly via contextual allowlist without weakening real PII masking.

---

## Part 2 — What Blind Outside-IDE Testing Broke (Before ➔ After)

![Outside-IDE detachment: 10-task success and latency Before/After](media/03_step2_avant_apres_v2.png)

| Metric (`T = 0.0`, ZDR, `0` dev history) | Before (`6` tools) | After (`7` clarified tools) |
| :--- | :---: | :---: |
| **`google/gemma-4-31b-it`** *(10 tasks)* | `9/10` (`90%`) — hallucinated on ZH search | **`10/10` (`100%`)** |
| **`qwen/qwen4-35b-a3b`** *(10 tasks)* | `9/10` (`90%`) — wrong tool on trap PDF | **`10/10` (`100%`)** |
| **Cold healthcheck (`ping`)** | **`24,510.5 ms`** *(loaded ML stack)* | **`0.3 ms`** (**`81,700×` faster**) |
| **Hybrid ZH search (`384d + BM25`)** | *Missing* | **`22.1 – 54.9 ms`** |

![Per-task latency and cost per 1,000 control actions](media/04_step2_latences_couts_v2.png)

- **`qwen/qwen4-35b-a3b` (`MoE 3B/35B`):** **`10/10`**, **`1.04 s`** avg, **`$0.090 / 1,000` actions** (**`1.65×` cheaper**).
- **`google/gemma-4-31b-it` (`Dense 31B`):** **`10/10`**, `1.23 s` avg, `$0.149 / 1,000` actions.

---

## Engineering Note

- Pure local CPU (`onnxruntime`, zero PyTorch for the two winners), `T = 0.0`, strict ZDR for external piloting calls.
- Internal assembly and detailed security policies remain intentionally private.

---

[⬅️ Previous Study](../03_multimodal_rag_pipeline/article_en.md) | [🏠 Back to Hub](../../README.md) | [Next Study ➡️](../05_progressive_detachment/article_en.md)
