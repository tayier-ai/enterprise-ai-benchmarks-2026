# Lire des factures, PDF piégés et scans en PME : 5 modèles Multimodaux/MoE et la vectorisation testés sur le terrain

![Coût, vitesse et podium /5 étoiles des 5 modèles Multimodaux/MoE](media/03_cout_qualite_vitesse_5_modeles_40_v2.png)

> ### En clair pour un dirigeant PME (sans jargon)
> - **Ne payez jamais une IA pour lire un PDF, un Word ou un Excel déjà numérique :** un moteur local lit vos 7 documents natifs en **`57 millisecondes`** pour **`0 €`**, tout en bloquant `4/4` pièges cachés (texte invisible, hors page, commentaire caché).
> - **Pour les scans et photos de factures, `4` modèles Multimodaux/MoE font `100 %` sans erreur de chiffre** dès **`$0.11` à `$0.25` les `1 000` documents** (`gemma-4-31b-it` et `qwen4-35b-a3b`), soit **`20×` plus rapide** qu'un moteur OCR/layout CPU lourd (`102,5 s` qui plante en mémoire).
> - **Pour retrouver un montant ou une norme ensuite (recherche IA / RAG) :** découper par paragraphes cohérents (`LlamaIndex`) **triple le rappel** (`60 %` vs `20 %` phrase par phrase), mais prouve aussi qu'une recherche vectorielle seule ne suffit jamais pour des montants exacts — il faut la coupler à une recherche exacte (mots-clés / SQL).

---

## 1. Comment les documents ont été testés (en clair)

En entreprise, un dossier client n'est jamais « propre » : il mélange des factures PDF numériques, des tableaux multi-colonnes, des photos/scans, des devis Word, des exports Excel aux dates cassées et parfois des textes cachés.

Nous avons donc passé **un banc fixe de `7` documents pièges** dans toute la chaîne réelle :
1. **5 fichiers natifs (`01` PDF multi-pages, `02` PDF multi-colonnes, `04` PDF piège sécurité à `4` signaux cachés, `05` devis Word avec commentaire XML caché, `06` Excel avec date invalide `32/13/2026`)** : lus localement sans aucun OCR ni appel IA.
2. **3 fichiers visuels/complexes (`02` multi-colonnes, `03` scan PDF image seule, `07` facture PME HD *Atelier Horizon Métal* ➔ *Valmont*, `2 820,00 € TTC`)** : envoyés en copie PNG dérivée (l'original reste intact) à **5 modèles Multimodaux/MoE** à température `0.0` et mode **Zero Data Retention (`ZDR`)**.
3. **Suite complète (découpage + vectorisation locale + recherche)** : nous avons indexé le texte extrait des `7` fichiers en local (`FastEmbed`, `384` dimensions) et posé **`5` vraies questions métier** (montant TTC Valmont, norme garde-corps, total HT, devis Word, date cassée Excel).

---

## 2. Comparatif des 5 modèles Multimodaux / MoE (barème objectif `/5 ★`, SANS bonus RGPD)

*(Tableau trié par prix croissant pour `1 000` documents images — barème objectif 100 % terrain sur `/5 ★` : Qualité `/2` + Vitesse `/1,5` + Coût `/1` + Sobriété tokens `/0,5`, zéro bonus RGPD artificiel.)*

| Modèle (`T = 0.0`, ZDR) | Type | Actifs / Total | Qualité OCR & chiffres | Vitesse moyenne | Tokens sortie (bavardage) | Coût / `1 000` docs | Note `/5 ★` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemma-4-31b-it`** | Dense Apache 2.0 | `31B` / `31B` | **`100,0 %`** (`3/3`) | `1 696 ms` | **`263`** | **`$0.1117`** | **`4,87 / 5 ★★★★★`** |
| **`qwen/qwen4-35b-a3b`** | MoE | **`3B`** / `35B` | **`100,0 %`** (`3/3`) | **`1 483 ms`** | `320` | `$0.2527` | **`4,85 / 5 ★★★★★`** |
| **`deepseek/deepseek-v4.1-flash-1214`** | MoE Raisonnement | MoE | **`100,0 %`** (`3/3`) | `2 623 ms` | **`791`** *(bavard)* | `$0.3120` | **`3,66 / 5 ★★★☆☆`** |
| **`google/gemini-3.5-flash-lite`** | Cloud Multimodal 5-en-1 | N/C (Cloud) | **`100,0 %`** (`3/3`) | `1 512 ms` | `266` | `$0.9983` | **`4,14 / 5 ★★★★☆`** |
| **`pixtral-12b-latest`** `[RGPD UE]` | Dense Multimodal | `12B` / `12B` | *Non mesuré* | *—* | *—* | *—* | *`N/M` (clé absente)* |

> **Transparence totale sur `pixtral-12b-latest` :** la clé API Mistral directe n'était pas configurée lors du test. Conformément à notre règle **zéro simulation**, aucun chiffre n'a été inventé.

---

## 3. Ce que les fiches marketing ne disent pas (échecs, lenteurs et pièges réels)

1. **`gemma-4-31b-it` est `2,3×` moins cher que `qwen4-35b-a3b` — mais plus lent sur facture dense (`3,11 s` vs `2,31 s`) :** son encodeur vision compresse une image HD en **`302–319` tokens** (contre `1 066–3 648` tokens chez `qwen4-35b-a3b`), mais ses `31B` actifs ralentissent dès que la réponse s'allonge (`571` tokens sur la facture HD).
2. **`deepseek-v4.1-flash-1214` met `4,24 s` sur la facture HD (`2×` plus lent que Gemini) :** modèle orienté raisonnement qui génère **`791` tokens en moyenne** (jusqu'à `1 142` tokens sur facture dense).
3. **`gemini-3.5-flash-lite` est le plus propre sur tableau dense (`2,03 s`), mais coûte `9×` plus cher (`$1.00 / 1k`) :** justifié uniquement si l'audio/vidéo natif dans le même modèle est requis.
4. **Pourquoi un moteur layout/OCR CPU lourd échoue en temps réel (`102,5 s`) :** `97,4 s` et `433,7 Mo` de RAM engloutis avant erreur de dépendance — à isoler dans un worker dédié, jamais dans la boucle synchrone API.

---

## 4. Segmentation, Vectorisation locale & Rappel réel

![Temps complet d'extraction et vectorisation et rappel Top-1 / Top-3](media/04_pipeline_p2_p8_vectorisation_40_v2.png)

| Stratégie (100 % local CPU) | Découpage | Vecteurs (`384d`) | Embeddings | Recherche `5` Q | Rappel Top-1 | Rappel Top-3 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`spaCy sentencizer`** (phrases courtes) | **`9,8 ms`** | `18` | `343,7 ms` | `29,9 ms` | `20 %` (`1/5`) | `20 %` (`1/5`) |
| **`LlamaIndex SentenceSplitter`** (`128` tok) | `5 057,6 ms` *(1er init)* | **`12`** | **`215,4 ms`** | **`27,2 ms`** | `20 %` (`1/5`) | **`60 %` (`3/5`)** |

**Leçon clé :** couper phrase par phrase sépare le nom du client de son montant (`20 %`). Regrouper en fenêtres cohérentes triple le rappel (`60 %`), mais rate encore les codes exacts (`NF P01-012`) — d'où l'obligation d'une **recherche hybride (Vecteur + mots-clés BM25 / SQL)**.

---

## 5. Tableau de Décision Final

| Besoin / Étape | Gagnant mesuré | Coût / Vitesse |
| :--- | :--- | :--- |
| **Documents natifs (PDF, Word, Excel) + Sécurité** | Moteur local natif (`0` appel IA, `4/4` pièges bloqués) | **`$0`** · **`57 ms`** (`7` docs) |
| **Scans & Factures images (Budget min.)** | **`google/gemma-4-31b-it`** (`4,87/5 ★`) | **`$0.11 / 1k`** · `1,70 s` |
| **Scans & Factures images (Vitesse + Qualité FR)** | **`qwen/qwen4-35b-a3b`** (`4,85/5 ★`) | `$0.25 / 1k` · **`1,48 s`** |
| **Factures denses + Audio/Vidéo tout-en-un** | **`google/gemini-3.5-flash-lite`** (`4,14/5 ★`) | `$1.00 / 1k` · `1,51 s` |
| **RAG / Vectorisation métier** | **`LlamaIndex` + `FastEmbed` + Hybride BM25** | **`$0`** (local) · `242 ms` |

---

## 6. Note technique pour ingénieurs

- `T = 0.0`, `max_tokens = 1600`, OpenRouter **ZDR strict**, copie PNG dérivée `150 DPI` (original intact).
- Embeddings locaux : `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (`384d`, cosinus L2).
- Le code d'orchestration interne et les règles métier restent volontairement privés.

---

[⬅️ Étude précédente](../02_facturx_500_tools/article_fr.md) | [🏠 Retour au Hub](../../README.md) | [Étude suivante ➡️](../04_local_privacy_onnx/article_fr.md)
