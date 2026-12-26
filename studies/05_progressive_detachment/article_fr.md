# Pourquoi tester votre agent IA dans votre IDE ne prouve rien : le Détachement Progressif en 4 étapes

![Échelle du Détachement Progressif en 4 étapes](media/01_echelle_detachement_4_etapes_v1.png)

> **En clair** — Un agent IA testé dans l'IDE qui l'a construit est testé par un grand modèle qui connaît déjà le projet, le développeur et chaque erreur passée. Ce test ne prouve presque rien sur la livraison réelle. Ma méthode : **détacher la validation de son berceau en 4 étapes** — IDE ➔ IA externe avec petit modèle aveugle ➔ CI/CD Windows & Linux ➔ Conteneur isolé. Si le composant tient avec un petit modèle aveugle dans un conteneur nu, il tient en production.

---

## 1. D'abord le pourquoi : un composant métier, pas un jouet

Les outils de codage IA sont faits pour les développeurs — c'est leur métier. Le malentendu commence quand on les propose tels quels à une entreprise : une PME n'a pas à apprendre le *prompt engineering* pour faire tourner ses opérations. **Un outil professionnel doit fonctionner comme un logiciel du quotidien** : interface claire, résultat vérifiable, problème réel résolu (argent, temps perdu, information dispersée).

---

## 2. Pourquoi le test dans l'IDE vous ment

Un grand modèle dans votre IDE est **trop indulgent** :
- Il connaît l'historique des conversations et les habitudes du projet.
- Quand une description d'outil est floue ou qu'un paramètre manque, **il complète silencieusement à la volée**.
- Des tests unitaires verts peuvent encore cacher un produit cassé : cette semaine, des tests unitaires 100 % verts sur un filtre local de confidentialité cachaient le fait que le moteur neuronal n'était même pas encore branché dans le vrai point d'entrée HTTP ! Seul le test de bout en bout l'a immédiatement démasqué.

---

## 3. L'échelle du Détachement Progressif (4 étapes)

1. **Étape 1 — L'IDE (le berceau) :** construire le code, les tests unitaires et les garde-fous de qualité. *Nécessaire, jamais suffisant.*
2. **Étape 2 — L'IA externe avec un petit modèle aveugle :** confier l'outil à un petit modèle externe qui ne reçoit que le `README` public et la liste des outils — zéro historique. Là où un grand modèle compense en silence, **le petit modèle échoue net** et pointe le vrai défaut. Sur un banc réel de `10` tâches aveugles, cette étape a exposé `3` faiblesses (dont un contrôle santé bloqué `24,5 s` ramené à `0,3 ms`) et porté deux petits modèles de `90 %` à **`100 %`**.
3. **Étape 3 — CI/CD Windows & Linux :** exécution automatisée avec fuseau horaire (`TZ=UTC`) et locale explicites, pour éliminer les écarts silencieux de dates ou de tris entre environnements.
4. **Étape 4 — Conteneur isolé nu :** image figée par empreinte exacte, utilisateur non-root, zéro accès Internet sortant et vérifications répétables.

---

## Conclusion

Écrire du code n'est plus la partie difficile. La partie difficile, c'est de **prouver qu'un composant IA tient debout tout seul, hors de son berceau, piloté par un petit modèle économique, avec des preuves déterministes.**

*(Les détails d'implémentation, scripts de contrôle et harnais d'audit internes restent volontairement privés.)*

---

[⬅️ Étude précédente](../04_local_privacy_onnx/article_fr.md) | [🏠 Retour au Hub](../../README.md) | Étude suivante ➡️ —
