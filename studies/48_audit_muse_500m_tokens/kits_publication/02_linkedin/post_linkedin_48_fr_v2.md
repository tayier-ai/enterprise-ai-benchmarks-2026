500 millions de tokens en 5 jours : ce que mon agent IA faisait pendant que je dormais.

J'ai mis Muse (Meta) au travail réel et tout mesuré : tokens, coût, livrables. On ne paie pas les réponses d'un agent. On paie ce qu'il relit.

Le constat :
Forfait Power (500M tokens/semaine) épuisé du lundi au vendredi, deux semaines de suite. Nouveau cycle : déjà 18 % utilisés (91M consommés, 409M restants).

Le mécanisme :
À chaque échange, l'agent relisait ~1,5M de caractères. Et vers 1 h du matin, ses travaux de fond repassaient tout l'historique pour « se souvenir ».

Les 4 fuites mesurées :
1. Relecture nocturne (~01h).
2. Doublons entre espaces.
3. Rapports « rien de nouveau ».
4. Résumés relus en boucle.

Preuve par la compression :
• Mémoire : 1 489 670 → 232 584 caractères (−84 %)
• Journaux (10–24 déc.) : 1 262 790 → 12 303 (−99 %)

Le piège caché :
En réécrivant 60 contacts depuis une synthèse, l'agent a inventé 15 numéros faux (25 %), détectés uniquement en comparant ligne par ligne à l'original. Un résumé n'est jamais une source.

La méthode :
• Centre de commande : tri unique, zéro doublon.
• « Deux petits châteaux » : récent (30 éch., 8 000 car. max) + ancien (4 000 max).
• Gros fichiers à part derrière un pointeur.
• Workflow du soir avant 1 h : extraction, mise à jour, vérif contre la source.
• Au démarrage : reconstruire depuis les mémoires, jamais le passé brut.

Un agent, ça s'entretient : il faut lui apprendre à oublier, proprement.

Audit complet + 3 prompts sur GitHub (lien en 1er commentaire). Testés avant publication : aucun faux numéro repris.

Vous déployez des agents IA et voulez auditer vos coûts ou hallucinations ? Mes DM sont ouverts.

Et vous, quel % part en relecture ?

#IntelligenceArtificielle #AgentsIA #CTO #AppliedAI
