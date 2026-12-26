# Why Testing Your AI Agent Inside Your IDE Proves Nothing: Progressive Detachment in 4 Steps

![4-Step Progressive Detachment Ladder](media/01_echelle_detachement_4_etapes_v1.png)

> **TL;DR** — An AI agent tested inside the IDE that built it is tested by a large model that already knows the project, the developer, and every past mistake. That proves almost nothing about delivery. My method: **detach validation from its birthplace in 4 steps** — IDE ➔ outside AI with a blind small model ➔ Windows & Linux CI/CD ➔ bare isolated container. If it holds with a blind small model inside a bare container, it holds in production.

---

## 1. First, the Why: a Business Component, Not a Toy

AI coding tools are built for developers — that's their job. The mistake is handing them as-is to businesses: an SME should not have to learn prompt engineering to run daily operations. **A professional tool must behave like everyday software** — clear interface, verifiable output, measurable business impact (money, time saved, scattered information).

---

## 2. Why Testing Inside the IDE Lies to You

A large model inside your IDE is **too forgiving**:
- It inherits your chat history and project conventions.
- When a tool description is vague or a parameter is missing, **it quietly fixes it on the fly**.
- Green unit tests can still hide a broken flow: just this week, 100% green unit tests on a local privacy filter hid that the neural engine wasn't even wired into the real HTTP entry point! Testing through the live entry point exposed it immediately.

---

## 3. The 4-Step Progressive Detachment Ladder

1. **Step 1 — The IDE (the birthplace):** write code, unit tests, and quality checks. *Necessary, never sufficient.*
2. **Step 2 — Outside AI with a blind small model:** hand the component to a small external model receiving only the public `README` and tool schemas — zero history. Where a large model quietly compensates, **the small model fails loudly**. On a real 10-task blind test, this exposed 3 flaws (including a 24.5 s blocking healthcheck reduced to 0.3 ms) and took two small models from `90%` to **`100%`**.
3. **Step 3 — Windows & Linux CI/CD:** automated execution with explicit `TZ=UTC` and locale settings, removing silent cross-OS date or sorting drift.
4. **Step 4 — Bare isolated container:** image pinned by exact digest, non-root user, no outbound Internet, and repeatable verification.

---

## Takeaway

Writing code is no longer the hard half. Proving that an AI component stands on its own — outside its birthplace, driven by an affordable small model, verified by deterministic outcomes — is what turns a demo into shippable software.

*(Internal audit harnesses, orchestration code, and exact gating implementations are intentionally kept private.)*

---

[⬅️ Previous Study](../04_local_privacy_onnx/article_en.md) | [🏠 Back to Hub](../../README.md) | Next Study ➡️ —
