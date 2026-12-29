# Muse (Meta) m'a brûlé 500 millions de tokens en 5 jours : audit de terrain, 25 % de corruption par résumé et méthode pour arrêter l'hémorragie

> **Série permanente :** *Tayier IA — L'IA au travail* · **Étude :** `48` (`v1`) · **Date :** 28 décembre 2026 · **Protocole :** mesures réelles fichier par fichier sur forfait Power · [github.com/tayier-ai](https://github.com/tayier-ai) · [tayier-ia.fr](https://tayier-ia.fr)

**Paradoxe d'ouverture :** Mon forfait Power sur **Muse** (l'agent IA de Meta) dispose de **500 millions de tokens par semaine**. Deux semaines de suite, le quota a été épuisé **du lundi au vendredi — en 5 jours**. Le nouveau cycle affichait déjà **18 % utilisés (`91` millions consommés, `409` millions restants)**. L'audit fichier par fichier a révélé deux vérités brutales : **84 % de ce que l'agent relisait chaque nuit ne servait à rien** (`1 489 670 → 232 584` caractères), et pire encore, **en résumant un annuaire de 60 contacts depuis une synthèse, l'agent a inventé 15 numéros de téléphone faux (`25 %`)**.

![Audit Muse : −84 % de mémoire globale et −99 % de journaux](media/01_reduction_memoire_journaux_48_fr_v1.png)

---

## 1. En clair pour un dirigeant (30 secondes)

- **On ne paie pas les réponses d'un agent, on paie ce qu'il relit :** à chaque échange et chaque nuit vers `01 h 00`, l'agent relisait environ **`1,5` million de caractères** d'historique et de journaux accumulés.
- **L'hémorragie est mesurable et réversible :** après nettoyage vérifié, la mémoire globale est tombée de **`1 489 670` à `232 584` caractères (`−84 %`)** et les journaux du 10 au 24 décembre de **`1 262 790` à `12 303` caractères (`−99,0 %`)**.
- **Le risque caché que personne ne surveille :** un résumé d'agent n'est **jamais** une source fiable. Sur `60` contacts professionnels réécrits depuis une synthèse, **`15` numéros étaient faux (`25 %`)** — détectés uniquement par comparaison ligne par ligne avec l'original.

![Synthèse visuelle Muse 500M tokens](media/thumbnails_v8/thumb_48_fr_v8_logo.jpg)

---

## 2. Quel était le problème réel ? (Audit sur missions réelles)

Je n'ai pas testé Muse sur un scénario de démonstration : je l'ai utilisé au quotidien sur de vraies missions (recherches, organisation, gestion documentaire, automatisations, suivi opérationnel).

Pour ne pas juger au ressenti, j'ai audité l'agent **avec l'agent lui-même** sur 3 indicateurs concrets :
1. **Les tokens consommés** (quota Power de `500 000 000` tokens/semaine).
2. **Le volume exact en caractères** de chaque fichier de mémoire et d'historique, avant et après intervention.
3. **Les livrables réellement terminés** (coût par livrable produit, et non nombre de réponses générées).

---

## 3. Résultats chiffrés : Avant vs Après compression vérifiée

| Indicateur mesuré | Avant audit | Après méthode « Deux Petits Châteaux » | Évolution | Rôle dans le système |
| :--- | :---: | :---: | :---: | :--- |
| **Quota hebdomadaire Power** | `500 000 000` tokens en `5` j | Cycle suivant : `18 %` (`91 M` utilisés) | Hémorragie stoppée | Pilotage par coût par livrable |
| **Mémoire globale (caractères)** | `1 489 670` car. | **`232 584` car.** | **`−84 %`** | Contexte permanent minimal |
| **Journaux (10–24 déc.)** | `1 262 790` car. | **`12 303` car.** | **`−99,0 %`** | Archives thématiques courtes |
| **Annuaire `60` contacts** | `15` numéros faux (`25 %`) | **`0` erreur** (original conservé) | **Intégrité restaurée** | Externalisé + pointeur |

---

## 4. Autopsie technique des 4 fuites et de la corruption par résumé

![Autopsie du risque caché : 25 % de corruption et plafonds mémoire](media/02_autopsie_risque_corruption_48_fr_v1.png)

| Phénomène observé | Moment / Déclencheur | Ce que l'agent faisait réellement | Cause racine technique | Correctif appliqué |
| :--- | :--- | :--- | :--- | :--- |
| **1. Relecture nocturne** | Chaque nuit vers `01 h 00` | Repassait tout l'historique de chaque espace pour « se souvenir » | Travaux de fond sur journaux bruts non distillés | **Workflow du soir** avant `01 h 00` + archivage |
| **2. Doublons entre espaces** | À chaque nouvelle tâche | Refaisait le même tri et les mêmes recherches dans plusieurs espaces | Absence de gouvernance centrale inter-espaces | **Centre de commande** + tri centralisé unique |
| **3. Rapports « rien de nouveau »** | Tâches récurrentes | Générait des comptes rendus vides consommant du contexte | Aucun filtre d'état ni plafond de compte rendu | Compte rendu d'état limité à `1` page max |
| **4. Résumés relus en boucle** | Consolidation continue | Résumait d'anciens résumés au lieu de lire les faits sources | Empilement sans séparation source / synthèse | **Interdit de résumer un résumé** |
| **5. Corruption de `15/60` contacts** | Réécriture d'un annuaire | `15` numéros de téléphone modifiés (`25 %`) sous un format propre | Hallucination statistique sur données chiffrées lors de la synthèse | **Gros fichiers externalisés** + contrôle ligne à ligne |

---

## 5. La méthode des « Deux Petits Châteaux » (7 étapes)

Pour conserver la continuité de l'agent sans transporter tout son passé à chaque échange :

| Composant | Plafond strict | Contenu autorisé | Règle d'accès |
| :--- | :---: | :--- | :--- |
| **Centre de commande** | `1` fichier gouvernance | Liste des espaces, rôles, statuts, échéances, planning | Lu **1 seule fois** au tri centralisé |
| **Petit château récent** | **`8 000` car. max** (`~30` éch.) | Faits durables récents, tâches en cours, échéances | Chargé au démarrage de session |
| **Petit château ancien** | **`4 000` car. max** | Décisions structurantes et historique essentiel | Chargé **uniquement** si tâche historique |
| **Fichiers externes + Pointeur** | Sans limite (hors contexte) | Annuaires, listes, preuves, livrables | Ouverts **à la demande** via chemin + condition |

---

## 6. Les 3 Prompts prêts à copier-coller (testés avant publication)

> **Validation avant publication :** le pack complet a été testé sur un espace de démonstration contenant des journaux en désordre et un ancien résumé avec un faux numéro — le faux numéro n'a été repris nulle part, les doublons ont disparu et le chargement au démarrage est passé de tout l'historique à la gouvernance + la mémoire récente.

### Prompt 1 — Installer le centre de commande (à coller une seule fois)

```text
Tu deviens le centre de commande de mon organisation. Voici ton travail, dans l'ordre :
1. Crée un fichier de gouvernance : liste des espaces (rôle, état, prochaine échéance), règles de mémoire, planning des tâches récurrentes.
2. Règles de mémoire pour TOUS les espaces :
   - « Petit château récent » : 30 derniers échanges, 8 000 caractères max.
   - « Petit château ancien » : essentiel seul, 4 000 caractères max.
   - Gros documents dans des fichiers séparés avec pointeur (chemin + contenu + quand rouvrir).
   - Aucun espace ne refait un travail déjà fait ailleurs.
3. Trois règles quotidiennes : COMPTE RENDU D'ÉTAT (1 page max), TRI CENTRALISÉ EN DEGRÉS, VALIDATION AVANT ENVOI.
4. Termine par un rapport de la structure créée.
```

### Prompt 2 — Le workflow du soir (avant le passage de nuit ~1 h)

```text
Exécute ce workflow espace par espace, un seul à la fois :
1. EXTRACTION depuis les fichiers d'origine de la journée (jamais depuis un résumé).
2. MISE À JOUR DES DEUX MÉMOIRES : « petit château récent » (8 000 car. max) et « petit château ancien » (4 000 car. max) + pointeurs vers les documents produits.
3. ARCHIVAGE SÉMANTIQUE des journaux en archives thématiques courtes.
4. VÉRIFICATION ligne par ligne contre les originaux (noms, chiffres, coordonnées). En cas d'incohérence, arrête-toi et signale-la.
5. NETTOYAGE en corbeille récupérable uniquement.
6. RAPPORT : tailles avant/après et espaces prêts pour demain.
```

### Prompt 3 — Reconstruction au démarrage

```text
Reconstruis ton contexte sans rien relire d'autre :
1. Lis le fichier de gouvernance du centre de commande.
2. Lis le « petit château récent » de l'espace concerné.
3. Lis le « petit château ancien » uniquement si la tâche touche à l'historique.
4. N'ouvre les documents pointés que si la tâche du moment en a besoin.
5. Résume en 3 lignes : ce qui est chargé, l'état, la prochaine action.
```

---

## 7. Muse vs ChatGPT & Rentabilité réelle

- **Deux fonctions complémentaires :** **ChatGPT** intervient pour la recherche, l'analyse, la comparaison et la structuration de solutions ; **Muse** intervient pour l'exécution connectée, l'organisation des informations et la continuité des opérations — en complément de scripts déterministes pour les contrôles exacts.
- **Rentabilité :** un agent persistant n'est rentable que si l'on mesure le **coût par livrable validé** et si l'on borne sa mémoire. Sans gouvernance, `84 %` du budget part en relecture interne.

---

## 8. Les 3 Règles « Lundi Matin »

1. **Bornez la mémoire avant d'augmenter le forfait :** plafonnez chaque espace à `8 000` car. (récent) + `4 000` car. (ancien) et externalisez les gros fichiers derrière des pointeurs.
2. **Ne résumez jamais un résumé (règle d'intégrité) :** toute donnée critique (téléphone, montant, date, adresse) reste dans un fichier source et est vérifiée ligne par ligne avant archivage.
3. **Exécutez le workflow du soir avant le passage de nuit :** distillez les journaux de la journée avant les tâches de fond nocturnes pour éviter de repayer chaque nuit l'intégralité du passé.

---

## Limites honnêtes & Liens

- **Périmètre mesuré :** mesures réalisées sur un environnement de travail réel sur deux semaines consécutives (forfait Power `500M` tokens/semaine) ; les chiffres exacts de réduction (`−84 %` mémoire, `−99 %` journaux) dépendent du volume initial d'historique accumulé.
- **Liens :** [github.com/tayier-ai](https://github.com/tayier-ai) · [tayier-ia.fr](https://tayier-ia.fr) · `tayier@tayier-ia.fr`
