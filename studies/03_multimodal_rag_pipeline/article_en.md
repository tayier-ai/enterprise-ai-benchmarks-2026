# Reading SME Invoices, Trapped PDFs & Scans: 5 Multimodal/MoE Models and Vectorization Tested in the Wild

![Cost, speed and /5-star podium of 5 Multimodal/MoE models](media/03_cout_qualite_vitesse_5_modeles_40_v2.png)

> ### TL;DR (for business leaders, zero jargon)
> - **Never pay an AI to read a native digital PDF, Word, or Excel file:** a local engine reads all 7 native files in **`57 milliseconds`** for **`$0`**, while blocking `4/4` hidden text traps (invisible text, off-page injection, hidden XML comments).
> - **For scans and invoice images, `4` Multimodal/MoE models hit `100%` numeric accuracy** from **`$0.11` to `$0.25` per `1,000` docs** (`gemma-4-31b-it` and `qwen4-35b-a3b`) — **`20×` faster** than a heavy CPU layout/OCR engine (`102.5 s` before failing).
> - **For semantic retrieval (RAG):** chunking by coherent paragraphs (`LlamaIndex`) **triples recall** (`60%` vs `20%` sentence-by-sentence), yet proves vector search alone misses exact codes — **hybrid search (Vector + BM25/SQL) is mandatory**.

---

## 1. How the documents were tested

Real company folders mix digital PDFs, multi-column quotes, scanned images, Word files with hidden comments, and Excel exports with broken dates. We ran a **fixed pack of `7` trap files** through the full pipeline:
1. **5 native files** (multi-page PDF, multi-column PDF, 4-signal security trap PDF, DOCX with hidden XML comment, XLSX with invalid date `32/13/2026`) processed locally with zero OCR and zero AI calls.
2. **3 visual/complex files** (multi-column PDF, scanned image-only PDF, HD SME invoice *Atelier Horizon Métal* ➔ *Valmont*, `€2,820.00 TTC`) sent as derived PNG copies (originals untouched) to **5 Multimodal/MoE models** (`T = 0.0`, **Zero Data Retention**).
3. **Full vectorization & retrieval:** local `FastEmbed` (`384d`) indexing + **`5` real business questions** (total TTC, safety norm, HT total, Word quote amount, invalid Excel date).

---

## 2. 5 Multimodal / MoE Models Compared (Objective `/5 ★`, No GDPR Bonus)

| Model (`T = 0.0`, ZDR) | Type | Active / Total | OCR & math accuracy | Avg latency | Output tokens | Cost / `1,000` docs | Score `/5 ★` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemma-4-31b-it`** | Dense Apache 2.0 | `31B` / `31B` | **`100.0%`** (`3/3`) | `1,696 ms` | **`263`** | **`$0.1117`** | **`4.87 / 5 ★★★★★`** |
| **`qwen/qwen4-35b-a3b`** | MoE | **`3B`** / `35B` | **`100.0%`** (`3/3`) | **`1,483 ms`** | `320` | `$0.2527` | **`4.85 / 5 ★★★★★`** |
| **`deepseek/deepseek-v4.1-flash-1214`** | Reasoning MoE | MoE | **`100.0%`** (`3/3`) | `2,623 ms` | **`791`** *(verbose)* | `$0.3120` | **`3.66 / 5 ★★★☆☆`** |
| **`google/gemini-3.5-flash-lite`** | Cloud Multimodal 5-in-1 | N/A (Cloud) | **`100.0%`** (`3/3`) | `1,512 ms` | `266` | `$0.9983` | **`4.14 / 5 ★★★★☆`** |
| **`pixtral-12b-latest`** `[EU GDPR]` | Dense Multimodal | `12B` / `12B` | *Not measured* | *—* | *—* | *—* | *`N/M` (key missing)* |

> **Zero-mock transparency:** the direct Mistral API key was not configured during this run; no numbers were fabricated for `pixtral-12b-latest`.

---

## 3. What model cards don't tell you (real slowdowns & traps)

1. **Why `gemma-4-31b-it` is `2.3×` cheaper than `qwen4-35b-a3b` — yet slower on dense invoices (`3.11 s` vs `2.31 s`):** its vision encoder compresses an HD invoice into **`302–319` input tokens** (vs `1,066–3,648` for `qwen4-35b-a3b`), cutting cost dramatically, while `31B` active parameters slow down when emitting `571` tokens.
2. **Why `deepseek-v4.1-flash-1214` takes `4.24 s` on the HD invoice:** reasoning-tuned output averages **`791` tokens** (up to `1,142`), doubling latency with no accuracy gain on pure OCR.
3. **Why `gemini-3.5-flash-lite` costs `9×` more (`$1.00 / 1k`):** crisp Markdown output in `2.03 s`, justified only when native audio/video is needed in the same model.
4. **Why heavy CPU layout/OCR fails real-time APIs (`102.5 s`):** `97.4 s` and `433.7 MB` RAM burned before throwing a missing-dependency error — run heavy layout engines in async workers only.

---

## 4. Local Segmentation, Vectorization & Retrieval Recall

![End-to-end extraction, vectorization timing and Top-1/Top-3 recall](media/04_pipeline_p2_p8_vectorisation_40_v2.png)

| Local CPU Strategy | Chunking | Vectors (`384d`) | Embedding | Search (`5` Q) | Top-1 Recall | Top-3 Recall |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`spaCy sentencizer`** (short sentences) | **`9.8 ms`** | `18` | `343.7 ms` | `29.9 ms` | `20%` (`1/5`) | `20%` (`1/5`) |
| **`LlamaIndex SentenceSplitter`** (`128` tok) | `5,057.6 ms` *(cold init)* | **`12`** | **`215.4 ms`** | **`27.2 ms`** | `20%` (`1/5`) | **`60%` (`3/5`)** |

**Key lesson:** sentence-only splitting separates a client's name from its invoice total (`20%`). Coherent windows triple recall (`60%`), yet exact codes (`NF P01-012`) still require **hybrid search (Vector + BM25/SQL)**.

---

## 5. Final Decision Table

| Pipeline Step | Measured Winner | Cost / Speed |
| :--- | :--- | :--- |
| **Native files (PDF, DOCX, XLSX) + Security** | Local native engine (`0` AI calls, `4/4` traps blocked) | **`$0`** · **`57 ms`** (`7` docs) |
| **Scans & Invoices (Lowest cost)** | **`google/gemma-4-31b-it`** (`4.87/5 ★`) | **`$0.11 / 1k`** · `1.70 s` |
| **Scans & Invoices (Speed + French)** | **`qwen/qwen4-35b-a3b`** (`4.85/5 ★`) | `$0.25 / 1k` · **`1.48 s`** |
| **Dense invoices + Native Audio/Video** | **`google/gemini-3.5-flash-lite`** (`4.14/5 ★`) | `$1.00 / 1k` · `1.51 s` |
| **Enterprise RAG / Vectorization** | **`LlamaIndex` + `FastEmbed` + Hybrid BM25** | **`$0`** (local) · `242 ms` |

---

## 6. Engineering Note

- `T = 0.0`, `max_tokens = 1600`, OpenRouter **strict ZDR**, derived `150 DPI` PNG copies (originals untouched).
- Local embeddings: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (`384d`, L2 cosine).
- Internal orchestration code and business rules are intentionally kept private.

---

[⬅️ Previous Study](../02_facturx_500_tools/article_en.md) | [🏠 Back to Hub](../../README.md) | [Next Study ➡️](../04_local_privacy_onnx/article_en.md)
