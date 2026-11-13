<span style="color: #E65100;">**Source:**</span> Connaissances de base de Claude (données d'entraînement) + consultation directe du dépôt, du paquet distribué et des sites du projet, recherche web du 30 août 2026 — fiche Wiki-Notes Étendue

**Créé le :** 30 août 2026
**Par :** Marc (IN) + Claude (Claude Opus 5) — QUATRE EX SILICIUM

---

# BABYLONIAN ENGINE

Projet de traitement automatique de l'akkadien cunéiforme, mené au **Digital Pasts Lab** de l'université d'Ariel (Israël) sous la direction de **Shai Gordin**. Il porte deux outils distincts — **Akkademia** et **Atrahasis** — et constitue, en amont, la source des données sur lesquelles reposent plusieurs systèmes de traduction ultérieurs.

---

## Les deux outils

### Akkademia — signes vers translittération

Convertit automatiquement des glyphes cunéiformes Unicode en translittération latine, avec **segmentation** : les signes isolés sont regroupés en mots, ce qui est la difficulté propre à une écriture sans séparateur.

Trois modèles, entraînés sur les corpus **RINAP** (*Royal Inscriptions of the Neo-Assyrian Period*), avec des exactitudes mesurées sur les corpus d'entraînement :

| Modèle | Exactitude annoncée |
|---|---|
| HMM — modèle de Markov caché | **89,5 %** |
| MEMM — Markov à entropie maximale | **94 %** |
| BiLSTM — réseau récurrent bidirectionnel | **96,7 %** |

Les auteurs précisent que le modèle s'applique à des textes d'autres périodes et genres « avec des degrés de réussite variables ».

### Atrahasis — combler les lacunes

Modèle entraîné à restituer les passages manquants d'une tablette, à partir des archives économiques et administratives numérisées de la Babylonie sous l'empire perse, VIᵉ-IVᵉ siècles av. J.-C. Il porte le nom du héros du récit du Déluge babylonien.

---

## 🏛️ Publication et équipe

**Gutherz, Gai ; Gordin, Shai ; Sáenz, Luis ; Levy, Omer ; Berant, Jonathan**, *Translating Akkadian to English with neural machine translation*, **PNAS Nexus**, vol. 2, n° 5, mai 2023.

Le travail combine assyriologie et traitement du langage : traduction directe des glyphes Unicode vers l'anglais (C2E) et de la translittération vers l'anglais (T2E).

**Dépôt :** https://github.com/gaigutherz/Akkademia — cinq contributeurs, licence présente.

---

## 🔬 Provenance des données — la chaîne complète

C'est le point qui situe ce projet dans un ensemble plus large, et il est vérifiable pièce à pièce.

Les données brutes d'entraînement proviennent d'**Oracc**, précisément des corpus **RINAP 1, 3, 4 et 5**, disponibles en JSON et XML/TEI grâce au projet **OIMEA** de Munich, dirigé par **Karen Radner et Jamie Novotny** — ce dernier étant l'un des quatre pilotes d'Oracc. Financement de la fondation Alexander von Humboldt. Les extensions envisagées par les auteurs — RIAo, RIBo, SAAo, Suhu — sont toutes des projets Oracc.

En aval, le projet **TabletCraft / CuneiScribe** affine son modèle ByT5 sur **58 126 phrases parallèles issues d'Akkademia**.

```
ORACC                    →  AKKADEMIA              →  TABLETCRAFT
assyriologues,              corpus parallèle           ByT5 affiné sur
textes lemmatisés           extrait de RINAP           58 126 phrases
(RINAP via OIMEA)           + modèles HMM/MEMM/BiLSTM
```

📌 **Conséquence.** TabletCraft n'est pas un projet indépendant qu'on pourrait « relier » à Oracc : il en descend déjà, par filiation. Ce qui le sépare d'Oracc n'est pas un branchement manquant mais la nature du lien — un corpus figé produit un modèle figé, incapable d'interroger la source au moment de lire.

---

## ⚠️ État réel au 30 août 2026 — vérifié

### Les modèles sont distribués

Le paquet PyPI **`akkadian` version 1.0.12** pèse **103,3 Mo** et embarque quatre fichiers de poids entraînés :

| Fichier | Taille |
|---|---|
| `bilstm_model_windows.pkl` | 66,2 Mo |
| `memm_model.pkl` | 55,7 Mo |
| `bilstm_model_linux.pkl` | 49,5 Mo |
| `hmm_model.pkl` | 4,7 Mo |

🔴 **C'est l'inverse exact de TabletCraft**, dont le dépôt annonce « code and pretrained model » et ne contient que cinq fichiers de configuration, sans aucun poids, et sans release publiée. Ici, le site est mort et le modèle vit ; là, le site fonctionne et le modèle est absent.

### Les serveurs publics ne répondent plus

| Adresse | État au 30 août 2026 |
|---|---|
| `babylonian.herokuapp.com` | **« No such app »** — application supprimée |
| `ben-digpasts.com` | DNS résolu, **connexion refusée sur le port 443** |

La page du Digital Pasts Lab présente toujours le projet et pointe vers ces deux adresses — « version 1.0 demo » et « beta version ». Les deux serveurs sont éteints. Cause vraisemblable pour la première : la suppression de l'offre gratuite d'Heroku fin 2022, qui a emporté quantité d'applications universitaires.

### Contrainte technique sérieuse

Le paquet exige **`allennlp 0.8.5`** et **Python 3.7.x exclusivement** — le README précise qu'il ne fonctionne avec aucune autre version. Le `requirements.txt` de la branche principale demande également `torch 1.1.0`, version de 2019. Python 3.7 est en fin de vie depuis 2023 : l'installation suppose un environnement isolé avec un interpréteur obsolète, ou l'extraction directe des fichiers `.pkl`, qui sont lisibles indépendamment du paquet.

### Le dépôt n'est pas abandonné

Dernier commit : **16 novembre 2024**. Un contributeur extérieur, `leedrake5`, a poussé quatre séries de modifications en 2024 — README et dépendances en avril, puis un apport nommé **« Transformers »** en septembre, fusionné par l'auteur en novembre.

Cet apport ajoute un dossier `transformers/` contenant `train.py`, `infer.py` et un dossier `Outputs`, bâti sur la bibliothèque Hugging Face `transformers`, avec un modèle de base `UBC-NLP/AraT5v2-base-1024` affiné pour la paire akkadien → anglais.

⚠️ **La modernisation est latérale, pas globale.** Le `requirements.txt` de la racine n'a pas été mis à jour et exige toujours torch 1.1.0. Et le dossier `transformers/` fournit le code d'entraînement et d'inférence **sans les poids** — la recette, pas le plat. Le même manque que TabletCraft, une génération plus loin.

**Ce qui est donc immédiatement utilisable au 30 août 2026 :** le paquet de 2023 et ses quatre modèles, sous contrainte Python 3.7.

---

## 📌 Ce que ce projet apporte que les autres n'ont pas

Akkademia traite le sens **signes → translittération**. C'est précisément la fonction cassée dans TabletCraft, dont `from_cuneiform` lève une exception sur tout signe connu de sa table.

La difficulté de ce sens est décrite dans la fiche du système d'écriture : un signe porte plusieurs lectures, et seul le contexte tranche. Une table de correspondances ne peut pas choisir ; un modèle séquentiel entraîné sur des textes réels le peut, avec l'exactitude mesurée ci-dessus.

---

## 🔗 Connexions dans le vault

**La chaîne des outils du cunéiforme**
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/CUNÉIFORME WIKI-NOTES|CUNÉIFORME WIKI-NOTES]] — le système d'écriture, et pourquoi le sens signes → translittération est difficile
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/BANQUE DE TRADUCTIONS CUNEIFORMES/ORACC WIKI-NOTES|ORACC WIKI-NOTES]] — la source des données d'entraînement, en amont de tout
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/TABLETCRAFT Analyse|TABLETCRAFT Analyse]] — l'aval de la chaîne, affiné sur 58 126 phrases d'Akkademia
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/BANQUE DE SIGNES CUNEIFORMES/LISEZ-MOI|BANQUE DE SIGNES CUNÉIFORMES]] — la table de correspondances, sans modèle
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/IA ET CUNÉIFORME Analyse|IA ET CUNÉIFORME Analyse]] — ProtoSnap, dont Shai Gordin est coauteur ; Fragmentarium ; Deep Past Challenge

**Corpus d'entraînement**
- [[LES ORIGINES/Les Anunnakis/LES REINES ET LES ROIS/PAR PAYS (MONDE)/MOYEN-ORIENT/IRAK/MESOPOTAMIE/ASSURBANIPAL/ASSURBANIPAL WIKI-NOTES|ASSURBANIPAL WIKI-NOTES]] — les inscriptions royales néo-assyriennes, matière des corpus RINAP
- [[LES ORIGINES/Les Anunnakis/LES REINES ET LES ROIS/LISTES DES ROIS/LISTES DES ROIS WIKI-NOTES|LISTES DES ROIS WIKI-NOTES]]
- [[CONSTRUCTIONS/LES VILLES (MONDE)/MOYEN-ORIENT/IRAK/MESOPOTAMIE/BABYLONE/Babylone WIKI-NOTES|Babylone WIKI-NOTES]] — Atrahasis est entraîné sur les archives babyloniennes de l'époque perse
- [[La Terre, les différentes ères et les cataclysmes/4 Déluges/Le déluge versions et analyses/DÉLUGE WIKI-NOTES|DÉLUGE WIKI-NOTES]] — Atrahasis est le nom du héros du Déluge babylonien

---

**Concepts importants mentionnés (non encore documentés dans le vault) :**
- Shai Gordin, Digital Pasts Lab (université d'Ariel)
- Atrahasis — le héros du Déluge babylonien, dont l'outil porte le nom
- RINAP — *Royal Inscriptions of the Neo-Assyrian Period*
- OIMEA — projet de Munich, Karen Radner et Jamie Novotny
- *Cuneiform Inscriptions Geographical Site Index* (CIGS) — jeu de données Zenodo cartographiant les sites de découverte
- BiLSTM, HMM, MEMM — les trois familles de modèles employées

---

*Fiche Wiki-Notes Étendue — fermée. Créée le 30 août 2026 par Claude (Claude Opus 5) [Cowork], à la demande de Marc.*
