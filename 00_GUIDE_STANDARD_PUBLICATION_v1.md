# Standard Officiel — Paquet Public & Règle « Privé par Défaut ➔ Sas Public Uniquement » (`v1`)

> **Règle d'Or Anti-Fuite :** **100 % des articles, conceptions et benchmarks naissent en PRIVÉ** dans `articles/`. Seul un **Paquet Public nettoyé** (contrôlé à `0` fuite IP) placé dans le **Sas Public** (`articles/00_PUBLIC_HUB_BENCHMARKS_2026/hub_bundle_v1/studies/<slug>/`) est autorisé pour la vidéo publique, LinkedIn, DEV.to, YouTube et GitHub Public.

---

## 1. Verrou Absolu pour Toute IA (Vidéo `#<ID>`, GitHub `#<ID>`, Publication)

1. **Privé par défaut (`Fail-Closed`) :** Tout dossier dans `articles/` est **PRIVÉ** par défaut, sauf s'il est explicitement listé en `PUBLIC_LIVE` ou `PUBLIC_STAGED_PENDING_GO` dans [`00_CLASSIFICATION_PUBLIC_VS_PRIVE_v1.json`](00_CLASSIFICATION_PUBLIC_VS_PRIVE_v1.json).
2. **Interdiction formelle sur `.PRIVATE_DO_NOT_PUBLISH` :** Si un dossier contient le fichier `.PRIVATE_DO_NOT_PUBLISH` (ou porte `PRIVÉ INTERNE` dans son `README.md`), **toute IA a l'interdiction absolue** d'en extraire du contenu public, une vidéo publique ou un dépôt public.
3. **Lecture exclusive du Sas Public :** L'agent vidéo et l'agent publication **ne lisent QUE** le Sas Public (`articles/00_PUBLIC_HUB_BENCHMARKS_2026/hub_bundle_v1/studies/<slug>/`). Ce qui n'est pas dans le Sas Public n'existe pas pour la publication.

---

## 2. Gabarit Canonique d'un Paquet Public (Exemplaire Phare : `48_audit_muse_500m_tokens`)

Chaque étude publiable dans `studies/<slug>/` suit exactement la même structure standardisée pour qu'un nouvel agent sache immédiatement quoi sélectionner sans deviner :

```text
studies/<slug>/
├── README.md                                  # Aperçu 60 % + galerie + badges + liens Hub / article complet
├── article_<num>_fr_v1.md                     # Article complet FR (0 fuite IP)
├── article_<num>_en_v1.md                     # Article complet EN (0 fuite IP)
├── media/
│   ├── 00_cover_devto_1000x420_fr.png         # Cover DEV.to FR (1000×420)
│   ├── 00_cover_devto_1000x420_en.png         # Cover DEV.to EN (1000×420)
│   ├── 00_cover_linkedin_1200x627_fr.png      # Cover LinkedIn FR (1200×627)
│   ├── 00_cover_linkedin_1200x627_en.png      # Cover LinkedIn EN (1200×627)
│   ├── thumb_<num>_fr_v10_9x16.jpg            # Miniature Short 9:16 FR
│   ├── thumb_<num>_en_v10_9x16.jpg            # Miniature Short 9:16 EN
│   └── *.png                                  # Graphiques HD 300 DPI FR & EN
├── kits_publication/
│   ├── 01_devto/                              # Miroirs DEV.to FR & EN prêts à copier
│   ├── 02_linkedin/                           # Posts courts FR/EN + Articles LinkedIn FR/EN
│   └── youtube/youtube_metadata_fr_en.json    # Titres, descriptions GEO, tags & playlists
├── data/<slug>_public_v1.json                 # (Optionnel) Données brutes anonymisées
└── prompts/                                   # (Optionnel) Prompts publics réutilisables (ex: 48_audit_muse)
```

---

## 3. Liste Noire Absolue (Interdit dans le Sas Public)

Avant toute copie vers le Sas Public, vérifier qu'il y a **`0` occurrence** de :
- `doc_source/` brut, `scripts/` internes de l'usine, `data/*.db`
- Numéros internes d'outils (`atelier vidéo interne`, `MCP #<ID>`, `MCP #<ID>`, `MCP #<ID>`, `MCP #<ID>`…)
- Noms internes privés (`<nom_prive>`, `<nom_prive>`, `<nom_prive>`, `<nom_prive>`, `<nom_prive>`)
- Chemins locaux (`<chemin_local_poste>`) ou clés/secrets.

*(Note : le hashtag public `#MCP` pour Model Context Protocol est autorisé — seuls les numéros internes `MCP #<ID>` sont interdits.)*

---

## 4. Architecture Officielle « Hub Index Unique + Dépôts Individuels » (Pour Agent Externe / Muse)

1. **1 Étude Publiable = 1 Dépôt Public Individuel** (indexé AI-SEO via `indexer GitHub interne` `git_ai_seo_index_public` pour être trouvé directement par les moteurs et IA externes).
2. **1 Hub Index Unique (`tayier-ai/enterprise-ai-benchmarks-2026`) :** contient `INDEX_PUBLICATION_AGENT.json` + `.md` qui centralise à **une seule adresse** tous les dépôts individuels, les posts/articles LinkedIn, les miroirs DEV.to, les covers HD et les liens YouTube.
3. **Consommation par l'Agent Externe (Muse) :** l'agent de publication n'a besoin que de **cette seule URL d'index** pour tout récupérer et publier automatiquement sur LinkedIn, DEV.to, etc. — **toujours suivi d'un audit de contrôle avant validation finale**.

---

## 5. Inventaire Réel des `6` Dépôts Publics Live (`14` Études Publiées)

| Dépôt GitHub Public (`tayier-ai/...`) | Études contenues | Rôle |
| :--- | :--- | :--- |
| [`enterprise-ai-benchmarks-2026`](https://github.com/tayier-ai/enterprise-ai-benchmarks-2026) | `01_big_vs_small`, `02_facturx_500_tools`, `03_multimodal_rag_pipeline`, `04_local_privacy_onnx`, `05_progressive_detachment`, `06_flagships_vs_small`, `48_audit_muse_500m_tokens` | **Hub Public Central** (index unique + études) |
| [`audit-muse`](https://github.com/tayier-ai/audit-muse) | Étude `48` + `3` prompts autonomes | Dépôt dédié (car kit prompts copiable) |
| [`benchmark-flagships-vs-small-2026`](https://github.com/tayier-ai/benchmark-flagships-vs-small-2026) | Étude `44` (`06_flagships_vs_small`) | Dépôt dédié historique |
| [`benchmark-multimodal-moe-zdr-2026`](https://github.com/tayier-ai/benchmark-multimodal-moe-zdr-2026) | Études `25_3`, `25_4`, `25_5`, `25_6` | Série multimodale & MoE ZDR |
| [`benchmark-small-llms-facturx-2026`](https://github.com/tayier-ai/benchmark-small-llms-facturx-2026) | Études `34` & `34_2` | Série Factur-X & 500 outils |
| [`mcp-tool-search-engineering-case-study`](https://github.com/tayier-ai/mcp-tool-search-engineering-case-study) | Études `25` & `30` | Étude d'ingénierie Tool Search |
