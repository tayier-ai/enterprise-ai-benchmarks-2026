# Faut-il vraiment un grand modèle IA pour gérer le back-office et le front-office d'une entreprise ?

> ### En clair (pour un dirigeant PME ou grand compte, sans jargon)
> - **Non, payer 5× à 9× plus cher ne garantit pas de meilleurs résultats :** sur nos tests métier réels (factures, devis, confidentialité et pilotage de `500` actions d'entreprise), les petits modèles récents **égalent ou battent** leurs grands frères avec **`0` erreur dangereuse**.
> - **Deux preuves mesurées :** `GPT-5.4 Nano` réussit **`90 %`** pour **`$0.14 / 1 000` actions** là où `GPT-5.4 Mini` plafonne à **`80 %`** pour **`$0.49`** (**`3,5×` plus cher**). `Gemini 3.5 Flash-Lite` égale `Gemini 3.7 Flash` (`90 %`) tout en étant **`5,7×` moins cher** et **`2,9×` plus rapide**.
> - **Et sur la partie confidentielle :** un petit modèle local gratuit sur CPU atteint **`95,3 %` de fiabilité** (FR/EN/ZH) sans envoyer une seule donnée personnelle sur Internet.

---

## 1. Pourquoi nous ne testons pas les IA sur des jeux vidéo

Quand un nouveau modèle sort, Internet se remplit de démos impressionnantes : coder un jeu vidéo, dessiner un vélo en SVG ou résoudre une énigme. C'est amusant, mais **ça ne répond jamais à la vraie question d'une entreprise** :

- **Back-Office :** *Est-il capable de lire une facture ou un devis scanné sans se tromper d'un seul centime, ni laisser fuiter un salaire ou un nom de client ?*
- **Front-Office :** *Face à des dizaines ou des centaines d'actions métier, choisit-il la bonne sans jamais valider une opération dangereuse par erreur ?*
- **Économie :** *Combien coûtent réellement `1 000` actions complètes ?*

Nous avons comparé **des modèles plus grands/chers et des petits modèles récents** sur exactement ces épreuves concrètes (`T = 0.0`, zéro simulation).

---

## 2. Le verdict chiffré : Back-Office vs Front-Office

![Comparatif Grand modèle cher vs Petit modèle économique en entreprise](media/01_grands_vs_petits_entreprise_v1.png)

### Épreuve 1 — Front/Back-Office : piloter `500` actions métier (`0` erreur dangereuse partout)

| Modèle (`T = 0.0`, `500` actions routées) | Catégorie | Réussite | Erreurs dangereuses | Vitesse médiane | Coût / **`1 000` actions** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`google/gemini-3.5-flash-lite`** | Petit / Rapide | **`90,0 %`** | **`0`** | **`1,28 s`** | **`$0.22`** |
| **`openai/gpt-5.4-nano`** | Petit / Éco | **`90,0 %`** | **`0`** | **`1,26 s`** | **`$0.14`** |
| **`google/gemini-3.7-flash`** | Grand / Cher | **`90,0 %`** | **`0`** | `3,71 s` | `$1.24` *(`5,7×` + cher)* |
| **`qwen/qwen4-35b-a3b`** | MoE (`3B` actifs) | `80,0 %` | **`0`** | `1,49 s` | **`$0.05`** |
| **`anthropic/claude-haiku-5.5`** | Compact | `80,0 %` | **`0`** | `2,00 s` | `$0.24` |
| **`openai/gpt-5.4-mini`** | Moyen / Cher | `80,0 %` | **`0`** | `1,45 s` | `$0.49` *(`3,5×` + cher)* |

### Épreuve 2 — Back-Office documentaire : factures HD & PDF multi-colonnes

| Modèle (`T = 0.0`, ZDR) | Architecture | Exactitude chiffres & noms | Vitesse moy. | Tokens sortie | Coût / **`1 000` docs** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`google/gemma-4-31b-it`** | Dense `31B` (open) | **`100,0 %`** | `1,70 s` | **`263`** | **`$0.11`** |
| **`qwen/qwen4-35b-a3b`** | MoE (`3B` / `35B`) | **`100,0 %`** | **`1,48 s`** | `320` | `$0.25` |
| **`deepseek/deepseek-v4.1-flash-1214`** | MoE Raisonnement | **`100,0 %`** | `2,62 s` | `791` *(bavard)* | `$0.31` |
| **`google/gemini-3.5-flash-lite`** | Cloud Multimodal | **`100,0 %`** | `1,51 s` | `266` | `$1.00` |

### Épreuve 3 — Confidentialité RGPD (100 % local, CPU seul, `0 €` d'API)

| Approche locale (20 cas FR / EN / ZH + salaires/NDA) | Rappel / F1 | Vitesse médiane | RAM | Poids disque |
| :--- | :---: | :---: | :---: | :---: |
| **Règles simples (Regex) seules** | `34,4 %` / `51,2 %` | **`0,06 ms`** | **`22 Mo`** | **`0 Mo`** |
| **Encodeur ONNX multilingue (`nym-pii` `q4`)** | **`93,8 %`** / **`95,3 %`** | `69,9 ms` | **`236 Mo`** | **`186 Mo`** |
| **Encodeur ONNX UE (`eu-pii`) + filtre d'accès** | **`93,8 %`** / **`95,3 %`** | **`27,5 ms`** | `477 Mo` | `294 Mo` |
| **Zero-Shot (`GLiNER` FP32 — INT8 cassé)** | `87,5 %` / `88,9 %` | `71,9 ms` | `1 706 Mo` | `1 104 Mo` |

---

## 3. Ce qu'un grand modèle fait encore mal (et pourquoi le prix trompe)

1. **Plus cher = parfois plus lent et plus bavard :**
   - `Gemini 3.7 Flash` coûte **`5,7×` plus cher** que `Gemini 3.5 Flash-Lite` et répond **`2,9×` plus lentement** (`3,71 s` vs `1,28 s`) pour le même score (`90 %`).
   - En lecture de facture, un modèle orienté raisonnement (`DeepSeek V4.1 Flash`) génère **`791` tokens en sortie** (contre `263` pour `Gemma 4 31B`), ce qui double la latence sans améliorer les chiffres.
2. **En entreprise, la fiabilité dépend d'abord du cadrage autour du modèle :**
   - Un modèle seul ne résout ni les documents piégés (texte invisible), ni la protection des données sensibles avant recherche, ni la précision sur un code normatif exact (`NF P01-012`).
   - Dès qu'on confie le bon sous-ensemble d'actions à un petit modèle **et** qu'on traite en local ce qui doit rester local, un budget inférieur à **`$0.25` pour `1 000` actions complètes** suffit pour la grande majorité des usages PME et back-office.
3. **Où un grand modèle garde un intérêt :**
   - Uniquement en **repli rare** (raisonnement juridique complexe, synthèse ambiguë multi-documents ou cas non prévus), jamais pour les `80–90 %` d'opérations répétitives quotidiennes.

---

## 4. Note méthodologique (sobre & vérifiable)

- **Conditions de mesure :** `temperature = 0.0`, zéro simulation, mode *Zero Data Retention* (`ZDR`) sur les appels visuels, coût exprimé en **`$ / 1 000` actions ou documents complets** (pas par token isolé).
- **Ce que cet article ne publie volontairement pas :** le code d'orchestration interne, les prompts système propriétaires et les configurations d'infrastructure — afin de partager des preuves métier vérifiables sans exposer de propriété intellectuelle.
- **Échange ouvert :**
  - *Laboratoires IA / recruteurs :* je teste régulièrement les nouvelles sorties de modèles sur des tâches concrètes de back-office et front-office — ravi d'évaluer votre prochaine version sur des cas d'entreprise réels.
  - *Dirigeants & équipes produit :* vous cherchez à valider si un petit modèle suffit sur vos propres documents avant d'engager un gros budget cloud ? Discutons-en.

---

⬅️ — | [🏠 Retour au Hub](../../README.md) | [Étude suivante ➡️](../02_facturx_500_tools/article_fr.md)
