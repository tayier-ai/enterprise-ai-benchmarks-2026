---
title: "Remplacer un test QA à 500 €/jour par une IA à $0,00034 ? 7 petits modèles testés"
published: false
description: "Benchmark réel sur 3 niveaux (application cassée vs réparée sur 7 formats) : 3 modèles à 9/9 dès $0,00034 et 4 modèles coupés par un plafond à 900 tokens."
tags: ai, testing, llm, automation
cover_image: "https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/thumb_49_fr_devto_1000x420.png"
canonical_url: "https://tayier-ia.fr"
---

# Remplacer un testeur QA humain à 500 €/jour par un petit modèle à $0.00034 ? Ce que 7 petits LLM ont vraiment fait sur notre application

**Paradoxe d'ouverture :** Une PME paie facilement 400 à 600 € par jour pour faire tester manuellement une application desktop et web avant livraison. Pourtant, lors de notre test terrain, **7 petits modèles ont piloté notre validateur synthétique 3-en-1 pour un coût total cumulé de $0.00449 (0,45 centime de dollar)** — et **4 d'entre eux ont malgré tout échoué sur la dernière ligne droite**, non pas par manque d'intelligence, mais à cause d'un plafond de `900` tokens qui a coupé leur rapport JSON en plein vol.

![Benchmark chart](https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/01_v12_fr_desktop.png)


> **Marque & Transparence :** Étude indépendante réalisée par **Tayier AI** ([tayier-ia.fr](https://tayier-ia.fr) · [github.com/tayier-ai](https://github.com/tayier-ai)). Tous les appels ont été exécutés en conditions réelles à `temperature=0.0` avec sauvegarde intégrale des réponses brutes.

---

## 1. Le Protocole en 3 Niveaux (Testeur Humain Synthétique 3-en-1)

Lorsqu'un client final télécharge une application desktop, deux mondes doivent fonctionner ensemble : **l'interface graphique** (clics, onglets, ouverture de fichiers réels) et **le socle système** (sidecar backend, résolution d'URL locale, repli autonome). Un robot purement API ne voit pas un bouton bloqué ; un script Playwright pur ne sait pas diagnostiquer un packaging desktop cassé.

Notre testeur synthétique **3-en-1** combine trois casquettes :
1. **Niveau 1 — Découverte & Appel MCP (`3.0 pts`) :** Le modèle reçoit le schéma réel des outils de validation et doit choisir le bon outil, le bon rôle (`HUM-05-synthetic-human-3in1-tester`) et les deux sondes requises (`desktop_packaging_and_backend_startup_probe` et `synthetic_human_ui_click_and_file_probe`).
2. **Niveau 2 — Pilotage réel sur application cassée vs réparée (`3.0 pts`) :** Le pipeline exécute réellement les sondes contre (a) une copie reproduisant un installeur desktop sans sidecar ni résolution `API_BASE` (`VERDICT: FAIL` attendu avec `2` anomalies `P0`) et (b) l'application réparée ouverte sur **7 fichiers réels** (`.xlsx`, `.csv`, `.pdf`, `.docx`, `.eml`, `.zip`, `.json`, `VERDICT: PASS` attendu).
3. **Niveau 3 — Rapport de Retour Actionnable pour l'IA (`3.0 pts`) :** À partir des findings bruts `P0`, le modèle doit produire un plan JSON strict citant les fichiers exacts à corriger (`main.rs`, `client49.ts`) et le statut de release.
4. **Efficience Coût / Latence (`1.0 pt`) :** Bonus proportionnel à la vitesse et au coût mesuré (barème pur `/10`, zéro biais artificiel).

---

## 2. Podium Complet des 7 Petits Modèles

![Podium des 7 petits modèles sur 3 niveaux](https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/01_podium_art49_fr_v2.png)

| Rang | Modèle | Région / Arch | N1 (`/3`) | N2 (`/3`) | N3 (`/3`) | Coût total (`$`) | Latence moy. | Score (`/10`) | Verdict |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **Gemini 3.5 Flash-Lite** | US · Flash-Lite | `3.0` | `3.0` | `3.0` | **`$0.00034`** | **`1.46 s`** | **`9.83`** | ★★★★★ |
| **2** | **Gemma 4 31B** | Open-Weights · Dense | `3.0` | `3.0` | `3.0` | `$0.00044` | `1.62 s` | **`9.81`** | ★★★★★ |
| **3** | **GPT-5.4 Nano** | US · Nano | `3.0` | `3.0` | `3.0` | `$0.00104` | `2.70 s` | **`9.65`** | ★★★★☆ |
| **4** | **Mistral 5 Nano** | UE · Dense | `3.0` | `3.0` | `0.0` | `$0.00033` | `3.75 s` | `6.61` | ★★★☆☆ |
| **5** | **DeepSeek V4.1 Flash** | CN · MoE | `3.0` | `3.0` | `0.0` | `$0.00080` | `3.52 s` | `6.59` | ★★★☆☆ |
| **6** | **Claude Haiku 5.5** | US · Haiku | `3.0` | `3.0` | `0.0` | `$0.00096` | `4.09 s` | `6.52` | ★★★☆☆ |
| **7** | **Qwen4 35B-A3B** | CN · MoE 3B actifs | `3.0` | `3.0` | `0.0` | `$0.00058` | `5.11 s` | `6.45` | ★★★☆☆ |

![Matrice de réussite par niveau](https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/02_matrice_art49_fr_v2.png)

![Coût vs Latence](https://raw.githubusercontent.com/tayier-ai/enterprise-ai-benchmarks-2026/main/studies/49_ai_qa_tester_00034_vs_500eur/media/03_cout_latence_art49_fr_v2.png)

---

## 3. Autopsie Technique des Échecs (Preuves Brutes)

**100 % des 7 modèles ont réussi les Niveaux 1 et 2 (`6/6` sur la découverte MCP et le pilotage E2E).** La fracture nette apparaît uniquement au **Niveau 3** sous contrainte `max_tokens=900` :

| Modèle | Statut N3 | Cause Technique Exacte (Sortie Brute Mesurée) | Impact en Production |
| :--- | :--- | :--- | :--- |
| **Gemini 3.5 Flash-Lite** | `PASS (3/3)` | JSON concis complet en `1.49 s` (`main.rs` + `src/services/api.ts`, `release_ready_before_fix: false`). | Prêt pour boucle CI/CD autonome. |
| **Gemma 4 31B** | `PASS (3/3)` | JSON propre en `1.56 s`, diagnostic précis du cycle de vie Tauri et des URLs relatives. | Meilleure option **Open-Weights / On-Premise**. |
| **GPT-5.4 Nano** | `PASS (3/3)` | JSON complet en `3.21 s`, mais coût `3x` supérieur à Gemini Flash-Lite (`$0.00104`). | Fiable mais moins compétitif en volume. |
| **Mistral 5 Nano** | `FAIL (0/3)` | `RAW_N3: ''` (`4.89 s`) — le raisonnement interne a consommé le budget de `900` tokens avant d'émettre le JSON. | Requiert `max_tokens >= 2000` ou désactivation du reasoning. |
| **Qwen4 35B-A3B** | `FAIL (0/3)` | `RAW_N3: ''` (`6.01 s`) — même saturation silencieuse du budget de tokens de réflexion. | Chaine vide si le budget de sortie est serré. |
| **DeepSeek V4.1 Flash** | `FAIL (0/3)` | Prose trop longue dans `root_causes` (`"F-01-SIDECAR (P0): ... Le binaire desktop est donc une coquille vide..."`) ➔ JSON **tronqué avant `}`**. | Parser JSON rejette la réponse incomplète. |
| **Claude Haiku 5.5** | `FAIL (0/3)` | Même verbosité excessive (`5.31 s`) ➔ troncature JSON en milieu de chaîne. | Doit recevoir une contrainte de concision stricte. |

### Contre-épreuve Avant / Après (`max_tokens = 900` ➔ `2048` + concision)

Pour prouver que l'échec venait bien du plafond de sortie et non d'un manque de capacité, nous avons relancé les 4 modèles en échec avec `max_tokens = 2048` :

| Modèle | N3 Avant (`900` tok) | N3 Après (`2048` tok) | Tokens sortie | Coût (`$`) | Latence |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Qwen4 35B-A3B** | `0.0 / 3.0` | **`3.0 / 3.0`** | `260` | `$0.00010` | `3.78 s` |
| **Mistral 5 Nano** | `0.0 / 3.0` | **`3.0 / 3.0`** | `802` | `$0.00017` | `4.56 s` |
| **DeepSeek V4.1 Flash** | `0.0 / 3.0` | **`3.0 / 3.0`** | `366` | `$0.00019` | `2.86 s` |
| **Claude Haiku 5.5** | `0.0 / 3.0` | **`3.0 / 3.0`** | `635` | `$0.00036` | `4.32 s` |

---

## 4. Les 3 Règles d'Architecture « Lundi Matin »

1. **Ne jamais donner `max_tokens <= 900` à un modèle à budget de réflexion (`Mistral 5 Nano`, `Qwen4`) :** sous `1 000` tokens, un modèle qui réfléchit en interne renvoie une chaîne vide. Fixez un plancher à `2 048` tokens (ou utilisez `response_format: json_schema`).
2. **Séparer le bras déterministe du cerveau LLM :** le validateur Playwright + audit statique doit produire des findings structurés (`P0`/`P1`, `step`, `recommended_fix`) *sans* LLM ; le petit modèle (`Gemini 3.5 Flash-Lite` ou `Gemma 4 31B` à `$0.0004`) ne sert qu'à orchestrer et synthétiser le plan de correction.
3. **Tester le packaging complet hors IDE avant toute release :** une application peut passer `100 %` des tests en navigateur local et échouer au double-clic utilisateur si le sidecar backend et la résolution d'origine (`tauri.localhost`) ne sont pas vérifiés automatiquement.

---

**Dépôt GitHub complet (données & protocole `T = 0.0`) :** [https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/blob/main/studies/49_ai_qa_tester_00034_vs_500eur/article_49_fr_v1.md](https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/blob/main/studies/49_ai_qa_tester_00034_vs_500eur/article_49_fr_v1.md)

