Can a $0.00034 small LLM replace a €500/day manual QA tester? Here is what 7 models actually did on our real desktop app.

Manual pre-release QA across desktop builds and real user file formats easily costs €400–€600/day. I benchmarked 7 small LLMs orchestrating our 3-in-1 synthetic human validator — total API spend across all 7 models combined was $0.00449.

The 3-level live benchmark (T = 0.0, zero mocks):
1. Pick the right automation tools & probes (desktop packaging + UI click/file probe).
2. Execute real checks against a broken build (must catch 2 P0 blockers) and the fixed build across 7 real files (.xlsx, .csv, .pdf, .docx, .eml, .zip, .json).
3. Emit a strict JSON engineering repair plan.

The unexpected fracture:
• All 7 models passed Levels 1 & 2 (6/6).
• Yet 4 of 7 dropped to 0/3 on the final Level 3 report under a 900-token output cap!
  - Mistral 5 Nano & Qwen4 35B-A3B returned empty strings (internal reasoning ate the budget).
  - DeepSeek V4.1 Flash & Claude Haiku 5.5 truncated their JSON mid-object due to verbose explanations.

The 3 first-pass champions (9/9 technical score):
1. Gemini 3.5 Flash-Lite: 9.83 / 10 ($0.00034 · 1.46s)
2. Gemma 4 31B (Open-Weights): 9.81 / 10 ($0.00044 · 1.62s)
3. GPT-5.4 Nano: 9.65 / 10 ($0.00104 · 2.70s)

Before/After Proof: raising max_tokens to 2,048 pushed all 4 failed models straight to 3/3.

Key takeaway: keep Playwright & static checks deterministic, and pay a $0.0004 small model only to orchestrate and diagnose.

Full study, heatmap & raw results on GitHub + DEV.to (links + video in 1st comment).

#QA #Automation #AIAgents #LLM #DevTools

---

FIRST COMMENT (ready to paste):
Full matrix & raw telemetry on GitHub: https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/tree/main/studies/49_ai_qa_tester_00034_vs_500eur
Full article on DEV.to (EN): <PASTE_DEVTO_EN_URL>
YouTube Short: <PASTE_YOUTUBE_EN_URL>
