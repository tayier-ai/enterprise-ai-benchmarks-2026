# Filtrer les données confidentielles en local CPU & tester hors IDE : 3 moteurs ONNX et 2 petits modèles à l'aveugle

![Matrice Rappel par catégorie et Faux-Positifs sur 20 cas pièges](media/01_matrice_recall_fp_v1.png)

> ### En clair pour un dirigeant PME (sans jargon)
> - **Les filtres par règles simples (Regex) ratent `65,6 %` des données personnelles** (`34,4 %` de rappel) : excellents sur IBAN/CB/clés API (`0,06 ms`), aveugles aux noms, adresses et textes multilingues FR/EN/ZH.
> - **Un petit encodeur neuronal local sur CPU (sans GPU, sans envoyer un octet dehors) monte à `95,3 %` F1** pour **`0 €`** et **`186 Mo` / `236 Mo` RAM** — tandis que `GLiNER INT8` s'effondre (`0.999 ➔ 0.00`) et pèse `1,7 Go` RAM en FP32.
> - **Testé ensuite hors IDE à l'aveugle avec 2 petits modèles :** ce test a révélé `3` bugs réels (dont un contrôle santé figé **`24,5 s`** ramené à **`0,3 ms`**) et porté **`qwen4-35b-a3b`** (`$0.090 / 1k` actions) et **`gemma-4-31b-it`** (`$0.149 / 1k`) à **`10/10` (`100 %`)**.

---

## Partie 1 — 3 moteurs ONNX CPU comparés sur 20 cas pièges (FR / EN / ZH + Salaires/NDA)

| Moteur testé (100 % CPU local) | Rappel | Structuré | FR | EN | ZH | Métier (Span / Gate) | FP | **F1** | **p50 CPU** | RAM | Disque | **Note `/10`** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`nym-pii-multilingual-ONNX` (`q4`)** | **`93,8 %`** | **`100 %`** | **`100 %`** | **`100 %`** | **`100 %`** | `0 %` / — | `1` | **`95,3 %`** | `69,9 ms` | **`236 Mo`** | **`186 Mo`** | **`9,36 / 10`** |
| **`eu-pii-multilang-v3` + Gatekeeper** | **`93,8 %`** | **`100 %`** | **`100 %`** | `87,5 %` | **`100 %`** | `50 %` / **`100 %`** | `1` | **`95,3 %`** | **`27,5 ms`** | `477 Mo` | `294 Mo` | **`9,36 / 10`** |
| **`GLiNER` ONNX (`model.onnx` FP32)** | `87,5 %` | `83,3 %` | **`100 %`** | **`100 %`** | `66,7 %` | **`100 %`** / — | `3` | `88,9 %` | `71,9 ms` | `1 706 Mo` | `1 104 Mo` | `7,25 / 10` |
| **Baseline 30 %** *(Regex + Checksums)* | `34,4 %` | `83,3 %` | `28,6 %` | `25,0 %` | `22,2 %` | `0 %` / — | **`0`** | `51,2 %` | **`0,06 ms`** | **`22 Mo`** | **`0 Mo`** | `7,07 / 10` |

![Podium Vitesse CPU vs Fiabilité F1, RAM et Disque](media/02_podium_vitesse_f1_v1.png)

### Les 3 enseignements majeurs
1. **L'effondrement caché de `GLiNER INT8` :** `model_int8.onnx` passe de `0.999` à `0.00` sur un nom français simple et oblige à charger `1,1 Go` disque / `1,7 Go` RAM en FP32 (`66,7 %` sur le chinois).
2. **Pourquoi l'hybride en 3 couches gagne :** **Règles déterministes** (IBAN/CB/clés API + liste blanche codes techniques) + **encodeur ONNX léger `186 Mo`** (`100 %` FR/EN/ZH) + **filtre local de niveau d'accès** (`restricted` sur salaires/NDA/marges en FR/EN/ZH).
3. **Le piège du faux-positif `"stock Lyon"` :** neutralisé par liste blanche contextuelle sans casser le masquage réel.

---

## Partie 2 — Ce que le test hors IDE à l'aveugle a cassé (Avant ➔ Après)

![Détachement hors IDE : réussite 10 tâches et latence Avant/Après](media/03_step2_avant_apres_v2.png)

| Indicateur (`T = 0.0`, ZDR, `0` historique dev) | Avant (`6` outils) | Après (`7` outils clarifiés) |
| :--- | :---: | :---: |
| **`google/gemma-4-31b-it`** *(10 tâches)* | `9/10` (`90 %`) — hallucine sur recherche ZH | **`10/10` (`100 %`)** |
| **`qwen/qwen4-35b-a3b`** *(10 tâches)* | `9/10` (`90 %`) — mauvais outil sur PDF piégé | **`10/10` (`100 %`)** |
| **Healthcheck (`ping`) à froid** | **`24 510,5 ms`** *(chargeait le ML)* | **`0,3 ms`** (**`81 700×` + rapide**) |
| **Recherche hybride ZH (`384d + BM25`)** | *Absent* | **`22,1 – 54,9 ms`** |

![Latences par tâche et coût pour 1 000 actions de pilotage](media/04_step2_latences_couts_v2.png)

- **`qwen/qwen4-35b-a3b` (`MoE 3B/35B`) :** **`10/10`**, **`1,04 s`** moy., **`$0.090 / 1 000` actions** (**`1,65×` moins cher**).
- **`google/gemma-4-31b-it` (`Dense 31B`) :** **`10/10`**, `1,23 s` moy., `$0.149 / 1 000` actions.

---

## Note technique

- CPU local pur (`onnxruntime`, zéro PyTorch sur les 2 gagnants), `T = 0.0`, ZDR strict sur le pilotage externe.
- L'assemblage interne et les règles détaillées restent volontairement privés.

---

[⬅️ Étude précédente](../03_multimodal_rag_pipeline/article_fr.md) | [🏠 Retour au Hub](../../README.md) | [Étude suivante ➡️](../05_progressive_detachment/article_fr.md)
