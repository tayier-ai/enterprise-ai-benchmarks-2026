Remplacer un testeur QA manuel à 500 €/jour par un petit modèle à $0,00034 ? Voici ce qui s'est vraiment passé en conditions réelles.

Avant de livrer une application desktop + web, faire tester manuellement chaque écran et chaque format de fichier coûte facilement 400 à 600 €/jour. J'ai testé 7 petits LLM pour piloter notre testeur humain synthétique 3-en-1 : coût total cumulé pour les 7 modèles = $0,00449 (moins d'un demi-centime).

Le protocole en 3 niveaux (T = 0.0, zéro mock) :
1. Choisir les bons outils et sondes QA (packaging desktop + clics UI).
2. Exécuter réellement le test sur une copie cassée (doit trouver 2 anomalies critiques P0) puis sur l'app réparée avec 7 vrais fichiers (.xlsx, .csv, .pdf, .docx, .eml, .zip, .json).
3. Rédiger le plan de correction JSON exact pour le développeur.

La surprise mesurée :
• 100 % des 7 modèles ont réussi les niveaux 1 et 2 (6/6).
• Mais 4 modèles sur 7 se sont effondrés à 0/3 sur le rapport final sous un plafond de 900 tokens !
  - Mistral 5 Nano et Qwen4 35B-A3B ont renvoyé une chaîne vide (réflexion interne saturée).
  - DeepSeek V4.1 Flash et Claude Haiku 5.5 ont coupé leur JSON en plein milieu par verbosité.

Les 3 champions à 9/9 dès le premier passage :
1. Gemini 3.5 Flash-Lite : 9,83 / 10 ($0,00034 · 1,46 s)
2. Gemma 4 31B (Open-Weights) : 9,81 / 10 ($0,00044 · 1,62 s)
3. GPT-5.4 Nano : 9,65 / 10 ($0,00104 · 2,70 s)

Contre-épreuve : en montant max_tokens à 2 048, les 4 modèles bloqués passent immédiatement à 3/3.

La règle : ne demandez pas à l'IA d'être le thermomètre (gardez Playwright déterministe), utilisez un petit modèle à $0,0004 pour orchestrer et diagnostiquer.

Étude complète, matrice et graphiques HD sur GitHub et DEV.to (liens + vidéo en 1er commentaire).

Comment automatisez-vous la recette avant mise en prod ?

#QA #Automatisation #AgentsIA #CTO #AppliedAI

---

1ER COMMENTAIRE (prêt à coller) :
Données brutes & matrice complète sur GitHub : https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/tree/main/studies/49_ai_qa_tester_00034_vs_500eur
Article DEV.to (FR) : <COLLER_LIEN_DEVTO_FR>
Vidéo YouTube : <COLLER_LIEN_YOUTUBE_FR>
