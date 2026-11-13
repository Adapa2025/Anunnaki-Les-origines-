**FICHE ANALYSE — Protocole strict**

**Sources mobilisées :**
- Article scientifique — arXiv 2608.02609, atelier C3NLP à ACL 2026
- Dépôt GitHub `GeoffreyWang1117/cuneiscribe` — README, ROADMAP, arbre des fichiers (lus le 30 août 2026)
- Page vitrine du projet — `geoffreywang1117.github.io/cuneiscribe/` (lue le 30 août 2026)
- Clipping Vision IA — vidéo YouTube du 30 août 2026, bloc « IA Déchiffrement tablettes »
- Presse spécialisée — Arkeonews, Indian Defence Review

*Créée le 30 août 2026 par Claude (Claude Opus 5) — demandée par Marc (IN) — aucune fiche Wiki-Notes associée à ce jour*

---

# TABLETCRAFT — ANALYSE

Système de traduction bidirectionnelle akkadien ↔ anglais avec rendu des signes cunéiformes. Premier outil ouvert permettant les deux sens : lire une tablette existante, et composer un texte rendu en signes.

---

## ⚠️ NOM DU PROJET — DEUX NOMS EN CIRCULATION

Le projet porte **deux noms**, et le point n'est pas stabilisé au 30 août 2026 :

- **TabletCraft** — nom du système dans l'article publié (arXiv 2608.02609, atelier C3NLP à ACL 2026)
- **CuneiScribe** — nom du paquet logiciel, de la commande, du README et de la page vitrine

Le dépôt s'est toujours appelé `cuneiscribe` — l'article lui-même donne cette adresse. Les messages de commit du dépôt montrent la bascule : <span style="color: #E65100;">« Initial commit: TabletCraft v0.2.0 »</span> puis <span style="color: #E65100;">« Rename to CuneiScribe — clearer name for cuneiform toolkit »</span>.

⚠️ La notice de citation du README annonce désormais l'article sous le titre **CuneiScribe**, alors qu'arXiv le référence sous **TabletCraft**. Le renommage n'a pas fini de se propager.

**Convention retenue pour cette fiche :** TabletCraft désigne le système publié, CuneiScribe le paquet installable.

---

## SOURCE : Article scientifique — arXiv 2608.02609

<span style="color: #E65100;">**Référence :**</span> Wang, Geoffrey. *TabletCraft: Bridging a 4,000-Year Cultural Gap with Bidirectional Akkadian NMT and Cuneiform Rendering*. Actes du 4ᵉ atelier *Cross-Cultural Considerations in NLP* (C3NLP), ACL 2026. Développé à l'USC Viterbi School of Engineering. https://arxiv.org/abs/2608.02609

**Ce que le système intègre, d'après l'article :**

- Un modèle de traduction fondé sur **ByT5**, entraîné sur **116 000 échantillons bidirectionnels**
- Un convertisseur de signes cunéiformes comptant **14 240 correspondances**, pour une couverture de **95,3 %** des unités
- Un moteur de rendu produisant l'image d'une tablette d'argile

Le choix d'un transformeur au niveau de l'octet (*byte-level*) est motivé dans l'article : il traite les diacritiques et les logogrammes de l'akkadien sans les décalages de vocabulaire qu'introduirait une segmentation classique.

**Ce que l'article revendique comme premier :** l'interaction **bidirectionnelle** avec l'écriture mésopotamienne. Les systèmes antérieurs fonctionnaient à sens unique — le cunéiforme entrait, l'anglais sortait, et personne ne pouvait répondre dans la langue d'origine.

---

## SOURCE : Dépôt GitHub et page du projet — lus le 30 août 2026

<span style="color: #E65100;">**Référence :**</span> https://github.com/GeoffreyWang1117/cuneiscribe · https://geoffreywang1117.github.io/cuneiscribe/ · Licence **Apache 2.0** · version **0.2.0** publiée sur PyPI

### Le mécanisme central — le contrôle de confiance

C'est l'élément que le clipping ne mentionne pas, et le plus important pour un usage documentaire. Le système **classe l'entrée avant de traduire** et **valide la sortie avant de rendre** les signes.

Principe déclaré par les auteurs sur leur page :

<span style="color: #E65100;">« Un outil qui dit "je ne suis pas sûr de ce mot" est cent fois plus fiable qu'un outil qui rend avec assurance du cunéiforme faux. »</span>

Chaîne de traitement :

| Étape | Ce qu'elle fait |
|---|---|
| Classificateur d'entrée | Range l'entrée en *nom/phrase courte*, *texte de style historique*, *à forte teneur en concepts modernes*, ou *anomale* — cette dernière est rejetée |
| Traduction | Modèle ByT5, akkadien ↔ anglais |
| Validateur de sortie | Contrôle les jetons inconnus, les combinaisons de signes rares, les lacunes de correspondance, la répétition excessive, l'expansion anormale de longueur |
| Repli | En cas d'échec du validateur : **translittération seule, avec avis de risque** — les signes ne sont pas rendus |
| Rendu | Conversion en signes puis tablette SVG/PNG, moins de 10 ms, sans GPU |

Exemples de classement donnés par les auteurs :

```
cuneiscribe classify "The king rules the land"
→ short, confiance 0.85, mode experience         (rendu sûr)

cuneiscribe classify "Send me an email about the algorithm"
→ modern, confiance 0.70, mode educational
   avertissement : 2 concepts modernes sans équivalent akkadien direct

cuneiscribe classify "<script>alert(1)</script>"
→ anomalous, confiance 0.90 — entrée rejetée
```

### Trois modes d'exploitation, définis dans la feuille de route

| Mode | Public visé | Comportement |
|---|---|---|
| **Experience** | Public, visiteurs de musée | Noms et phrases courtes → tablette. Modèles en cache, rapide, réserves minimales mais présentes |
| **Educational** | Étudiants, enseignants | Affiche toutes les couches intermédiaires : entrée → translittération → correspondances de signes → tablette. Met en évidence les correspondances incertaines |
| **Research** | Chercheurs | Traitement par lots, export des translittérations, des journaux de correspondance et des rapports d'échec. **Par défaut : « requires human review »** |

📌 Le mode **Research** est celui qui correspondrait à un travail de corpus : traitement en série depuis CSV/JSONL, avec journal complet et rapport des échecs. Les auteurs y inscrivent d'emblée l'exigence de relecture humaine.

### Versionnement — cinq artefacts liés à chaque publication

Corpus d'entraînement, règles de prétraitement, point de contrôle du modèle, table des signes, moteur de rendu. Justification donnée par les auteurs : si un utilisateur signale <span style="color: #E65100;">« cette phrase paraissait différente le mois dernier »</span>, il faut pouvoir retracer quel artefact a changé.

---

## INSTALLATION ET USAGE

<span style="color: #E65100;">**Référence :**</span> README du dépôt, section *Install* et *Quick Start*, lue le 30 août 2026.

### Installation de base

```
pip install cuneiscribe
```

### Ce qui fonctionne sans le modèle

La conversion **translittération → signes cunéiformes** ne demande aucun modèle : elle repose sur la table des 14 240 correspondances.

```
cuneiscribe cuneiform "LUGAL dan-nu"        → 𒈗 𒆗𒉡
cuneiscribe info LUGAL                      → 𒈗, U+12217
cuneiscribe render "šar kiš-ša-ti" -o tablet.svg
cuneiscribe classify "The king rules"       → short, 0.85, experience
```

En Python :

```python
from cuneiscribe import CuneiScribe, classify
tc = CuneiScribe()
result = tc.transliterate_and_render("LUGAL dan-nu", output_path="tablet.svg")
```

### Ce qui exige le modèle de traduction

La traduction proprement dite — donc **lire une tablette** — passe par la commande `craft`, qui prend le chemin du modèle en paramètre :

```
cuneiscribe craft "The king rules" --model models/byt5-base-akkadian --json
```

```python
tc = CuneiScribe(model_path="models/byt5-base-akkadian")
result = tc.craft("The mighty king")
result.akkadian      # translittération
result.cuneiform     # signes Unicode
result.confidence    # 0.0 à 1.0
result.suggestion    # "render" / "render_with_caveat" / "fallback"
result.warnings      # liste des réserves
```

❓ Question ouverte : le dépôt contient un répertoire `models/byt5-base-akkadian`, mais la procédure exacte d'obtention des poids — téléchargement séparé, présence dans le dépôt, ou hébergement sur Hugging Face — n'a pas été établie lors de la lecture du 30 août 2026.
Source qui la pose : lecture directe du README, qui donne le chemin sans documenter son remplissage.

### Démonstration web locale

```
pip install cuneiscribe[serve]
python -m cuneiscribe.interfaces.demo --model models/byt5-base-akkadian --share
```

Interface Gradio à quatre panneaux. ⚠️ **Elle tourne en local uniquement.** La page vitrine du projet ne propose aucune démonstration en ligne — ses seuls liens sortants sont le dépôt, PyPI et la feuille de route. Rien ne peut être essayé depuis un navigateur sans installer le paquet.

### Traitement par lots

Fichiers CSV/JSONL, avec journalisation complète et rapport des échecs.

---

### 🔴 LES POIDS DU MODÈLE NE SONT PAS DANS LE DÉPÔT — vérifié le 30 août 2026

La question ouverte posée plus haut est tranchée par l'examen direct du répertoire `models/byt5-base-akkadian` du dépôt, consulté le 30 août 2026. Il contient **cinq fichiers, tous de configuration** :

`added_tokens.json` · `config.json` · `generation_config.json` · `special_tokens_map.json` · `tokenizer_config.json`

**Aucun fichier de poids** — ni `model.safetensors`, ni `pytorch_model.bin`. Le répertoire porte la configuration du modèle et son tokeniseur, pas le modèle entraîné. Ordre de grandeur attendu pour des poids ByT5-base : autour de 2 Go, ce qui explique leur absence d'un dépôt Git ordinaire.

⚠️ **Le README annonce pourtant** <span style="color: #E65100;">« Code and pretrained model »</span> à cette adresse, et l'article arXiv reprend la même formule. L'écart entre l'annonce et le contenu réel du dépôt n'est expliqué nulle part dans la documentation consultée.

**Conséquence pratique.** À l'installation par `pip install cuneiscribe`, tout ce qui ne dépend pas du modèle fonctionne — conversion translittération → signes, recherche de signe, rendu de tablette, classification d'entrée. La commande `craft`, c'est-à-dire **la traduction elle-même**, ne peut pas s'exécuter tant que les poids n'ont pas été obtenus par une voie que la documentation ne donne pas.

📌 **Piste distincte relevée à cette occasion, non testée :** un autre modèle public de traduction du cunéiforme existe sur Hugging Face — `praeclarum/cuneiform`, réseau de traduction du sumérien et de l'akkadien entraîné sur le corpus CDLI au format ATF. Projet indépendant de TabletCraft, antérieur, non documenté à ce jour dans le vault.

❓ Question ouverte : les poids sont-ils déposés ailleurs — Hugging Face, page personnelle de l'auteur, dépôt annexe — ou le modèle entraîné n'est-il tout simplement pas encore publié ?
Source qui la pose : écart entre l'annonce du README et le contenu réel du répertoire, constaté le 30 août 2026.

## LIMITATIONS DÉCLARÉES PAR LES AUTEURS

Reproduites du README, section *Limitations* :

- Le sens **anglais → akkadien** produit des <span style="color: #E65100;">« translittérations modernes approximatives, pas du texte ancien authentique »</span>
- Entraînement sur des données **néo-assyriennes et vieux-babyloniennes** ; les autres dialectes akkadiens — les textes commerciaux vieil-assyriens sont cités en exemple — peuvent être de qualité <span style="color: #E65100;">« substantiellement inférieure »</span>
- Malgré 14 240 correspondances de signes et un dictionnaire de 17 000 lemmes, <span style="color: #E65100;">« les données propres à un domaine comptent davantage que la taille du modèle »</span>
- **Anglais uniquement** — aucune interface en français

Performance annoncée du modèle bidirectionnel ByT5-base : **49,1 BLEU**.

Avertissement placé par les auteurs en tête de leur propre README :

<span style="color: #E65100;">« Toutes les sorties sont des approximations produites par machine. Consultez une expertise assyriologique pour tout usage de recherche ou destiné au public. »</span>

---

## SOURCE : TEST DIRECT DU PAQUET — 30 août 2026

<span style="color: #E65100;">**Référence :**</span> paquet `cuneiscribe` 0.2.0 téléchargé depuis PyPI et exécuté dans l'environnement Linux isolé de la session Cowork, le 30 août 2026. **Aucune installation sur la machine de Marc.** Ce qui suit n'est pas lu dans la documentation : c'est constaté à l'exécution.

### Ce que le paquet contient réellement

Le paquet pèse **139 Ko**. Son fichier le plus lourd est la table de correspondances, `knowledge/transliteration_mapping.json`, **603 Ko** — soit plus que tout le reste du code réuni. Elle porte deux dictionnaires : **14 240 entrées** translittération → signes, et **1 779 entrées** signes → translittérations.

Dépendances déclarées obligatoires : **Python ≥ 3.9**, `torch ≥ 2.0`, `transformers ≥ 4.35`, `sacrebleu`, `pandas`, `numpy`, `Pillow`, `svgwrite`. L'installation standard tire donc **plusieurs gigaoctets de PyTorch** pour un paquet de 139 Ko.

### 🔴 Les quatre couches ne sont pas découplées à l'import

La documentation annonce quatre couches indépendantes — « *modifiez le modèle, mettez à jour les tables de signes ou ajoutez un dialecte sans perturber les interfaces* ». À l'exécution, `import cuneiscribe` échoue sans PyTorch : `ModuleNotFoundError: No module named 'torch'`. Le `__init__.py` du paquet importe l'ensemble des modules, dont le traducteur.

**Contournement vérifié :** le module `knowledge/cuneiform.py` n'importe que `re`, `json`, `pathlib` et `typing`. Chargé directement par son chemin (`importlib.util.spec_from_file_location`), il fonctionne **sans PyTorch et sans le modèle**. La conversion translittération → signes est donc utilisable seule, contrairement à ce que l'installation laisse croire.

### Ce qui fonctionne — vérifié à l'exécution

| Entrée | Sortie |
|---|---|
| `LUGAL dan-nu` | 𒈗 𒆗𒉡 |
| `lugal dan-nu` | 𒈗 𒆗𒉡 |
| `šar kiš-ša-ti` | 𒊬 𒆧𒊭𒋾 |
| `ša naq-ba i-mu-ru i-šid ma-a-ti` | 𒊭 𒅘𒁀 𒄿𒈬𒊒 𒄿𒋃 𒈠𒀀𒋾 |
| `a-da-pa` | 𒀀𒁕𒉺 |
| `en-ki` | 𒂗𒆠 |
| `e-ri-du` | 𒂊𒊑𒁺 |
| `ma-ar-du-uk` | 𒈠𒅈𒁺𒊌 |

**Deux questions antérieurement ouvertes, tranchées :** le convertisseur **normalise la casse** (`LUGAL` et `lugal` donnent le même signe), et il **accepte indifféremment les diacritiques et leur équivalent ASCII** — `šar` comme `szar`, `kiš` comme `kisz`.

### 🔴 Le sens signes → translittération est cassé dans la version publiée

`from_cuneiform` — la fonction qui lit une tablette — lève une exception sur **tout signe présent dans la table** :

```
𒈗 → TypeError: sequence item 0: expected str instance, list found
𒀀 → TypeError
𒊭 → TypeError
```

**Cause identifiée, ligne 133 de `knowledge/cuneiform.py`.** La table inverse associe à chaque signe une **liste** de lectures possibles — 𒀀 se lit `a`, `aia2`, `aya2`, `'u4`… ce qui est linguistiquement exact, un signe cunéiforme étant polyvalent. Mais la fonction accumule ces listes puis exécute `"-".join(result)`, qui exige des chaînes. Elle ne réussit que sur les signes **absents** de la table, où elle produit un code de repli du type `[U+12217]`.

Défaut systématique, non marginal, dans la version **0.2.0** distribuée sur PyPI — celle que le clipping Vision IA invite à installer.

### 🔴 Faux positifs silencieux sur une entrée non translittérée

Le convertisseur ne comprend pas ce qu'on lui donne : il découpe et cherche dans la table. Une entrée en langue moderne produit donc un résultat qui a l'apparence du succès :

| Entrée | Sortie | Ce qui s'est passé |
|---|---|---|
| `bonjour` | `[bonjour]` | Échec franc, visible |
| `le roi` | `𒇷 [roi]` | ⚠️ **`le` a été pris pour une syllabe akkadienne** et rendu par un signe réel |

📌 Conséquence pour tout usage documentaire : une sortie contenant des signes n'est pas une preuve que l'entrée était de l'akkadien. Le contrôle de confiance décrit dans la feuille de route agit en amont de la traduction, pas sur cette conversion-là.

**Limite de couverture constatée au passage :** `pa-ko` rend `𒉺[ko]` — la syllabe `ko` est absente de la table, l'akkadien ne distinguant pas la voyelle /o/. Tous les noms modernes ne se translittèrent pas.

### Ce que le pipeline complet exige, étage par étage

| Étage | État |
|---|---|
| Français → anglais | ❌ Hors du périmètre de l'outil — « *currently English-only* » |
| Anglais → akkadien translittéré | ❌ Exige le modèle ByT5, **absent du dépôt et d'aucune release** |
| Translittération akkadienne → signes | ✅ **Fonctionne**, sans modèle, sans PyTorch si chargé hors du paquet |
| Signes → translittération | ❌ **Cassé** en 0.2.0 (voir ci-dessus) |

⚠️ **Aucune release publiée sur le dépôt GitHub** au 30 août 2026 — dernière voie par laquelle les poids auraient pu être distribués, fermée elle aussi. Le dépôt compte **deux contributeurs** : `GeoffreyWang1117` (Zhaohui Wang) et `claude`, signature déposée par Claude Code sur les commits qu'il a produits.
## SOURCE : LA FILIATION DU MODÈLE — établie le 30 août 2026

<span style="color: #E65100;">**Référence :**</span> README du dépôt `gaigutherz/Akkademia` ; Gutherz, Gordin, Sáenz, Levy & Berant, *Translating Akkadian to English with neural machine translation*, PNAS Nexus 2/5, mai 2023 ; paquet PyPI `akkadian` 1.0.12 examiné le 30 août 2026.

Le modèle de TabletCraft est affiné sur **58 126 phrases parallèles issues d'Akkademia**, projet du *Babylonian Engine* mené à l'université d'Ariel par Shai Gordin. Or Akkademia tire ses données brutes d'**Oracc**, précisément des corpus **RINAP 1, 3, 4 et 5**, mis en forme par le projet OIMEA de Munich sous la direction de Karen Radner et Jamie Novotny — ce dernier étant l'un des quatre pilotes d'Oracc.

```
ORACC  →  AKKADEMIA  →  TABLETCRAFT
```

📌 **Conséquence pour l'usage.** TabletCraft n'est pas un outil indépendant qu'il faudrait « relier » à Oracc : il en descend déjà. Ce qui manque n'est pas un branchement mais la nature du lien — un corpus parallèle figé produit un modèle figé, incapable d'interroger la source au moment de lire. C'est aussi ce qui explique la limitation déclarée par les auteurs : entraîné sur du néo-assyrien et du vieux-babylonien, les inscriptions royales étant la matière de RINAP.

🔴 **Et le maillon intermédiaire distribue ce que celui-ci n'a pas.** Le paquet PyPI `akkadian` 1.0.12 pèse 103,3 Mo et embarque **quatre fichiers de poids entraînés**, dont un BiLSTM de 66,2 Mo annoncé à 96,7 % d'exactitude sur ses corpus. TabletCraft annonce « code and pretrained model » et ne livre que cinq fichiers de configuration.

Akkademia traite en outre le sens **signes → translittération**, celui-là même dont `from_cuneiform` est incapable ici.

⚠️ Contrepartie sérieuse : le paquet exige Python 3.7 et `allennlp 0.8.5`, et les deux serveurs publics du projet sont éteints. Détail complet dans [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/BABYLONIAN ENGINE WIKI-NOTES|BABYLONIAN ENGINE WIKI-NOTES]].

---
## 🔴 CONTRADICTION INTERNE — DEUX TRADUCTIONS DU MÊME VERS

Le projet publie **deux traductions incompatibles du même vers**, dans ses deux vitrines, toutes deux présentées comme démonstration.

Le vers en question est l'ouverture de l'Épopée de Gilgamesh, qui sert aussi de titre babylonien à l'œuvre :

**Translittération :** `ša naq-ba i-mu-ru i-šid ma-a-ti`
**Signes :** 𒊭 𒅘𒁀 𒄿𒈬𒊒 𒄿𒋃 𒈠𒀀𒋾

| Emplacement | Traduction affichée |
|---|---|
| Page vitrine du projet | <span style="color: #E65100;">« He who saw the Deep, the foundation of the land »</span> |
| README du dépôt GitHub | <span style="color: #E65100;">« What Naqba saw, the fortress of all the lands »</span> |

**La première est la traduction reçue.** *Ša nagba īmuru* — « Celui qui a vu l'Abîme » — est le titre de la version standard babylonienne de l'épopée, et la formule par laquelle elle est identifiée dans la tradition assyriologique. *Išid māti* désigne le fondement, l'assise du pays.

**La seconde est fausse sur deux points.** Elle traite *naqba* — l'Abîme, le Profond — comme un **nom propre**, transformant un terme cosmologique en personnage nommé « Naqba ». Et elle rend *išid*, le fondement, par « forteresse ».

<span style="color: #0D47A1;">🔵 [OBSERVATION IA] : Ce qui n'est pas établi, c'est laquelle des deux sort du modèle. Si c'est la bonne, le README affiche une régression par rapport à la vitrine. Si c'est la mauvaise, la vitrine présente une traduction humaine comme une démonstration du système. Trancher exige d'installer le paquet et de lui soumettre le vers.</span>

<span style="color: #0D47A1;">🔵 [OBSERVATION IA] : La forme que prend cette erreur est celle qui coûterait le plus cher sur un corpus mésopotamien — un terme chargé transformé en nom propre inventé. Une lecture rapide ne la détecte pas : « Naqba » a l'apparence d'un nom akkadien plausible. Sur un texte peu connu, rien ne signalerait l'écart.</span>

**Dégradation reconnue par les auteurs eux-mêmes**, dans leur exemple Shakespeare : « To be, or not to be » revient en akkadien qui se retraduit <span style="color: #E65100;">« Him, and not him — to ask »</span>.

---

## SOURCE : Clipping Vision IA du 30 août 2026 — écarts relevés

<span style="color: #E65100;">**Référence :**</span> Chaîne Vision IA, vidéo YouTube du 30 août 2026, bloc « IA Déchiffrement tablettes » (timestamp 08:00) — https://www.youtube.com/watch?v=6MLmxquCa6E. La transcription avait été clippée dans le vault IN IA ; **Marc l'a supprimée le 30 août 2026, après dispatch complet.** La vidéo reste la source citable.

Ce que la vidéo rapporte exactement, et qui est confirmé : le caractère open source, le caractère bidirectionnel, les 116 000 paires d'entraînement, le rattachement à l'université de Californie du Sud, l'installation par une simple commande Python, et l'antériorité des travaux d'Ariel et Tel-Aviv depuis 2023 sur la traduction akkadien → anglais.

Le motif qu'elle avance pour expliquer que la majorité des tablettes reste non traduite mérite d'être retenu : <span style="color: #E65100;">« non pas parce qu'on ne sait pas les lire, mais parce qu'il n'y a pas assez de spécialistes sur terre pour les traiter toutes »</span>. Chaque tablette demande des heures de travail d'un expert formé pendant des années.

🔴 **L'écart principal, établi par le test du même jour.** La vidéo affirme : <span style="color: #E65100;">« vous pouvez l'installer d'une simple commande sur Python »</span>, puis <span style="color: #E65100;">« vous pouvez maintenant les traduire facilement »</span>. La commande installe le paquet, pas le modèle — et sans modèle la traduction ne s'exécute pas. Le sens signes → translittération est par ailleurs cassé dans la version publiée. **La promesse centrale du bloc — lire une tablette — repose sur deux étages dont aucun ne fonctionne.** Voir la section « SOURCE : TEST DIRECT DU PAQUET » ci-dessus.

⚠️ **Autres écarts.** La vidéo ne mentionne ni le contrôle de confiance, ni les limitations déclarées par les auteurs, ni le double nom du projet. Elle date l'écriture cunéiforme d'« environ 3400 ans avant notre ère », ce qui est cohérent avec les estimations usuelles, mais l'énonce comme « plus de 5000 ans » dans la même phrase — les deux chiffres ne se recouvrent pas exactement.

---

## ❓ QUESTIONS OUVERTES

❓ Question ouverte : quelle est la qualité réelle du système sur les corpus qui intéressent la BdC — textes de type Šurpu, listes rituelles, tablettes néo-assyriennes ? L'entraînement couvre le néo-assyrien, mais les auteurs signalent que les données propres à un domaine pèsent davantage que la taille du modèle.
Source qui la pose : section *Limitations* du README.

❓ Question ouverte : le mode Research permet-il de soumettre une translittération déjà établie par un assyriologue, plutôt qu'une image ou un texte brut — c'est-à-dire de vérifier une lecture existante plutôt que d'en produire une ?
Source qui la pose : description du traitement par lots, qui mentionne CSV/JSONL sans préciser le format d'entrée attendu.

---

## 📌 UNICODE — CE QUI REND CES SIGNES MANIPULABLES

Point technique vérifié le 30 août 2026, indépendant de l'outil : le cunéiforme est **du texte**, pas de l'image. Le bloc Unicode *Cuneiform* couvre U+12000 à U+123FF, complété par *Cuneiform Numbers and Punctuation* à partir de U+12400.

Conséquence directe pour le vault : un signe cunéiforme s'écrit dans une fiche, s'indexe et se retrouve par la recherche d'Obsidian comme n'importe quel mot. Le premier caractère du bloc, **U+12000**, est 𒀀 — le signe *a*, l'eau.

Deux réserves pratiques :
- Une police ne couvrant pas le bloc affiche des carrés vides ; sous Windows, c'est *Segoe UI Historic* qui porte ces signes. Le caractère reste correctement stocké même quand l'affichage échoue.
- Chaque signe occupe deux unités de code UTF-16 : une ligne de 11 signes est comptée 26 par un compteur naïf. Sans effet dans Obsidian, à surveiller pour tout script traitant du texte caractère par caractère.

---

## LIENS VAULT

**Le corpus savant, en regard de l'outil automatique :**

- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/BANQUE DE TRADUCTIONS CUNEIFORMES/ORACC WIKI-NOTES|ORACC WIKI-NOTES]] — Oracc édite et lemmatise les textes un par un, par des spécialistes ; TabletCraft tente de traduire par modèle. Les deux emploient la même convention ATF de translittération, `sza` pour ša. Ce qu'Oracc fait avec des années de travail humain est précisément ce que le modèle absent prétendait automatiser.

**Le système d'écriture lui-même :**

- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/CUNÉIFORME WIKI-NOTES|CUNÉIFORME WIKI-NOTES]] — fiche encyclopédique du cunéiforme, créée le 30 août 2026. Elle documente précisément ce qui rend l'automatisation difficile : polyphonie des signes, homophonie, absence de séparation des mots. La polyvalence qui met en échec `from_cuneiform` n'est pas un défaut du logiciel, c'est une propriété de l'écriture.

**Les autres projets d'IA appliqués au cunéiforme :**

- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/IA ET CUNÉIFORME Analyse|IA ET CUNÉIFORME Analyse]] — Fragmentarium, ProtoSnap, Deep Past Challenge ; le vainqueur du Deep Past emploie ByT5, comme TabletCraft, sur le vieil-assyrien que ce README cite parmi ses points faibles

*Sens sortant — densification du 30 août 2026, sur demande de Marc.*

**Corpus akkadien du vault — ce que l'outil prétend savoir lire :**

- [[LES ORIGINES/Les Anunnakis/ADAPA, Apkkalu, Abgals/ADAPA/ADAPA Analyse|ADAPA Analyse]] — la fiche du vault qui porte le plus de translittérations akkadiennes et de discussions philologiques (Talon, Cavigneaux, Milstein, Sasson, Izre'el). Terrain d'essai naturel pour éprouver l'outil sur du texte réellement documenté.
- [[LES ORIGINES/Les Anunnakis/ADAPA, Apkkalu, Abgals/ADAPA/ADAPA WIKI-NOTES|ADAPA WIKI-NOTES]]
- [[LES ORIGINES/Les Anunnakis/Autres personnages/MOYEN-ORIENT/IRAK/MESOPOTAMIE/GILGAMESH/GILGAMESH synthèse|GILGAMESH synthèse]] — l'épopée dont le vers d'ouverture sert de test de fiabilité ci-dessus
- [[LES ORIGINES/Tablette des destinées/Tablettes de la destinée WIKI-NOTES|Tablettes de la destinée WIKI-NOTES]]

**Où les tablettes ont été trouvées et déchiffrées :**

- [[LES ORIGINES/Les Anunnakis/LES REINES ET LES ROIS/PAR PAYS (MONDE)/MOYEN-ORIENT/IRAK/MESOPOTAMIE/ASSURBANIPAL/ASSURBANIPAL WIKI-NOTES|ASSURBANIPAL WIKI-NOTES]] — bibliothèque de Ninive, programme royal de collecte et de traduction, et déchiffrement au XIXᵉ siècle. L'outil documenté ici prolonge cette histoire par un autre moyen.
- [[CONSTRUCTIONS/LES VILLES (MONDE)/MOYEN-ORIENT/IRAK/MESOPOTAMIE/ERIDU/ERIDU Analyse|ERIDU Analyse]] — porte des translittérations, dont la Lamentation pour Eridu

**Corpus rituel — le type de texte que Marc a rapproché du dossier de Fréland :**

- [[LES ORIGINES/Les Anunnakis/ADAPA, Apkkalu, Abgals/Magie et sorcellerie, prêtrise/MAGIE ET SORCELLERIE, PRÊTRISE WIKI-NOTES|MAGIE ET SORCELLERIE, PRÊTRISE WIKI-NOTES]] — série Šurpu
- [[LES ORIGINES/Les Anunnakis/ADAPA, Apkkalu, Abgals/Les sept esprits impitoyables/LES SEPT ESPRITS IMPITOYABLES WIKI-NOTES|LES SEPT ESPRITS IMPITOYABLES WIKI-NOTES]] — série Šurpu

**Question de méthode en traduction :**

- [[Chronologie des civilisations/Période Moderne/Personnages période moderne/ECRIVAINS - CHERCHEURS/ANTON PARKS/ANTON PARKS WIKI-NOTES|ANTON PARKS WIKI-NOTES]] — lectures du sumérien contestées par l'assyriologie académique. Une traduction automatique et une traduction hétérodoxe posent la même question sous deux formes : à quoi reconnaît-on qu'une lecture est fondée ?

⚠️ **Sens entrant non posé.** Les liens réciproques — depuis ces fiches vers celle-ci — n'ont pas été écrits. Plusieurs de ces fiches sont des **Wiki-Notes fermées**, qui ne se complètent pas sans autorisation portant sur cette modification précise.

---

## À COMPLÉTER

- Procédure d'obtention des poids du modèle `byt5-base-akkadian` — non établie
- Test réel du vers de Gilgamesh par l'outil installé, pour trancher laquelle des deux traductions vient du modèle
- Essai sur un extrait de type Šurpu, corpus qui intéresse directement la BdC
- Version française : inexistante, à surveiller dans la feuille de route
- Comparaison avec les travaux d'Ariel et Tel-Aviv (2023), cités par le clipping comme antérieurs et unidirectionnels — non documentés à ce jour dans le vault

---

*Fiche ouverte — Analyse évolutive. Créée le 30 août 2026 par Claude (Claude Opus 5) [Cowork], à la demande de Marc.*
