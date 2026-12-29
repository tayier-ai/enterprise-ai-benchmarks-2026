# Prompt 2 — Le workflow du soir

À lancer **chaque soir**, avant les traitements de nuit de l'agent (chez moi, le passage de ~1 h du matin — celui qui brûle les tokens).

---

Exécute ce workflow dans cet ordre exact, espace par espace, un seul à la fois :

1. EXTRACTION. À partir des fichiers d'origine de la journée (jamais à partir d'un résumé existant), extrais les faits durables : noms, dates, décisions, statuts en attente, montants, coordonnées, tâches en cours, prochaines échéances.
2. MISE À JOUR DES DEUX MÉMOIRES. Mets à jour le « petit château récent » (30 derniers échanges, 8 000 caractères maximum) et le « petit château ancien » (essentiel seul, 4 000 caractères maximum). Pour chaque document produit aujourd'hui, écris un pointeur dans la mémoire : chemin du fichier + ce qu'il contient + quand le rouvrir. C'est ce lien qui garde la connexion entre la mémoire et les documents.
3. ARCHIVAGE SÉMANTIQUE. Transforme les journaux de la journée en archives thématiques courtes : un fichier par sujet, faits seuls, sans ce qui est déjà enregistré dans les mémoires.
4. VÉRIFICATION. Compare le résultat aux fichiers d'origine, ligne par ligne pour les noms, les chiffres et les coordonnées. Un résumé peut contenir des erreurs : si tu trouves une incohérence, arrête-toi et signale-la, ne supprime rien.
5. NETTOYAGE. Seulement après vérification : déplace les journaux d'origine en corbeille récupérable (jamais de suppression définitive le jour même).
6. RAPPORT. Tailles avant / après de chaque fichier, ce qui a été conservé, ce qui a été archivé, et les espaces prêts pour demain.

Interdits : compresser un résumé de résumé ; travailler sur deux espaces en même temps ; inventer un fait absent des fichiers d'origine.
