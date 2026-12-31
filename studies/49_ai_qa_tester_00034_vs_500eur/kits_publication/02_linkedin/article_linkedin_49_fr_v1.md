# Testeur QA à 500 €/jour vs Petit Modèle à $0,00034 : Audit Complet en 3 Niveaux

*Publié initialement sur [tayier-ia.fr](https://tayier-ia.fr) · Données et graphiques complets sur [GitHub](https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/tree/main/studies/49_ai_qa_tester_00034_vs_500eur)*

**Image de couverture LinkedIn (`1200×627`) :** `media/thumb_49_fr_linkedin_1200x627.png`

---

## Introduction (Jour 3)

Un logiciel peut être « 100 % vert » dans vos tests unitaires et échouer au double-clic chez le client final (binaire backend absent, erreur d'URL relative, onglet bloqué sur un fichier `.xlsx` ou `.pdf` réel). Nous avons donc évalué **7 petits modèles** pour piloter notre testeur humain synthétique **3-en-1** (`T = 0.0`, coût total de l'étude : `$0,00449`).

## 1. Podium & Matrice de Fracture au Niveau 3

- **100 % de réussite aux Niveaux 1 et 2 (`6/6`)** pour l'ensemble des `7` modèles (sélection d'outils + exécution réelle sur build cassé puis réparé sur `7` formats).
- **3 champions à `9/9` dès le premier essai :** `Gemini 3.5 Flash-Lite` (`9,83/10`, `$0,00034`, `1,46 s`), `Gemma 4 31B` (`9,81/10`, `$0,00044`, `1,62 s`), `GPT-5.4 Nano` (`9,65/10`, `$0,00104`).
- **4 modèles à `0/3` au Niveau 3 sous `max_tokens=900` :** `Mistral 5 Nano` et `Qwen4` ont saturé leur budget de réflexion interne (chaîne vide), `DeepSeek V4.1 Flash` et `Claude Haiku 5.5` ont tronqué le JSON.

*(Insérer les graphiques `media/01_podium_art49_fr_v2.png` et `media/02_matrice_art49_fr_v2.png`)*

## 2. Contre-épreuve à `2 048` tokens & 3 Règles Lundi Matin

En passant simplement `max_tokens` de `900` à `2 048`, **les `4` modèles en échec passent instantanément à `3,0/3,0`**.

1. Ne jamais plafonner un modèle à réflexion sous `1 000` tokens sur du JSON structuré (`>= 2 048` recommandé).
2. Garder Playwright et les sondes packaging 100 % déterministes ; ne confier que l'orchestration et le diagnostic au LLM à `$0,0004`.
3. Tester systématiquement le package compilé hors IDE avant chaque livraison client.
