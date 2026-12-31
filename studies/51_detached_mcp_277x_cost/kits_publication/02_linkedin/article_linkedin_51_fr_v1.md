# Détachement Hors IDE d'un Serveur MCP : GPT-6.3 Astra vs Opus 5.6 vs Qwen4 vs Gemma 4

*Publié initialement sur [tayier-ia.fr](https://tayier-ia.fr) · Données et tableaux complets sur [GitHub](https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/tree/main/studies/51_detached_mcp_277x_cost)*

**Image de couverture LinkedIn (`1200×627`) :** `media/thumb_51_fr_linkedin_1200x627.png`

---

## Introduction (Jour 3)

Un outil IA développé dans un IDE bénéficie toujours de la mémoire de session du développeur. Nous avons voulu savoir ce qu'il se passe quand on coupe cette mémoire (`T = 0.0`, zéro historique) sur notre propre serveur de **`112` outils** avec `2` grands modèles et `2` petits modèles (`1,97 $` de coût total d'expérimentation).

## 1. Classement Hors IDE & Écart de `277×`

- **`GPT-6.3 Astra` (`8/8`, `64,1 s`, `$293,04/1k`)** domine `Claude Opus 5.6` (`7/8`, `118,1 s`, `$684,51/1k`).
- **`Qwen4 35B-A3B` (`$2,47/1k` moyen, `$1,87/1k` sur Tâche 1)** égale les grands phares sur workflow cadré à **`277×` à `282×` moins cher**.
- **`Gemma 4 31B` (`15,6 s`, `$5,17/1k`)** est `7,6×` plus rapide qu'Opus et atteint `100 % PASS` dès que les schémas sont explicités.

*(Insérer les graphiques `media/01_v12_fr_desktop.png` et `media/02_latence_moyenne_fr_desktop.png`)*

## 2. Les 3 Bugs Cachés Découverts Grâce au Détachement

1. **Crash JS silencieux sur champ `lat` optionnel absent** → corrigé par normalisation tolérante côté serveur.
2. **Faux positif `4/4 PASS` laissant passer des placeholders non remplacés** → bloqué par porte déterministe `PLACEHOLDER_NOT_REPLACED`.
3. **Regex de fidélité trop large** → resserrée + tests unitaires.
