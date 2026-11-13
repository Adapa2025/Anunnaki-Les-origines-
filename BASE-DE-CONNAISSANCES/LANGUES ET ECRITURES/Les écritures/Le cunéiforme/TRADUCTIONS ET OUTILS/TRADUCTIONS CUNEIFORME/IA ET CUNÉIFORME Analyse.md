**FICHE ANALYSE — Protocole strict**

**Sources mobilisées :**
- LMU Munich — communiqué *Electronic Babylonian Literature: playing with the source of world literature*, 30 janvier 2023
- Sarah Cascone, *Artnet News*, 14 août 2024, d'après le *New York Times* du 12 août 2024
- Patricia Waldron, *Cornell Chronicle*, 4 mars 2025
- Mikulinsky, Alper, Gordin, Jiménez, Cohen, Averbuch-Elor, *ProtoSnap: Prototype Alignment for Cuneiform Signs*, arXiv 2502.00129, 31 janvier 2025
- Deep Past Initiative — site deeppast.org, consulté le 26 octobre 2026
- ShanghaiTech University — communiqué du 30 avril 2026
- Billet *Deep Past Challenge: Lessons from Kaggle's Akkadian-to-English Translation Competition*, Substack *jovyan*, sans auteur ni date, consulté le 26 octobre 2026

*Créée le 26 octobre 2026 par Claude (Claude Opus 5.5) [Cowork] — validée par Marc (IN) — Wiki-Notes de référence : [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/CUNÉIFORME WIKI-NOTES|CUNÉIFORME WIKI-NOTES]]*

---

# IA ET CUNÉIFORME — ANALYSE

Réceptacle des sources sur l'application de l'intelligence artificielle aux tablettes cunéiformes. Les projets documentés ici interviennent à trois étapes distinctes du travail : **recoller** les fragments, **lire** les signes, **traduire** les textes.

<span style="color: #6A1B9A;">Marc (IN) : « Est-ce qu'on a fait des progrès dans la traduction des tablettes cunéiformes avec l'intelligence artificielle ? »</span> *(26 octobre 2026 — question à l'origine de la fiche)*

---

## L'ENJEU CHIFFRÉ

Le *Cornell Chronicle* du 4 mars 2025 estime à quelque **500 000** le nombre de tablettes cunéiformes conservées dans les musées, dont une fraction seulement a été traduite et publiée. Le cunéiforme compte plus de mille signes distincts, dont la forme varie selon les époques et les scribes ; les numérisations en deux dimensions abondent, mais les données annotées qui permettraient d'entraîner des modèles sont rares.

La page d'accueil de la Deep Past Initiative affiche trois chiffres — plus de **22 000 tablettes**, **4 000 ans**, **50 % non traduites** — sans préciser à quel ensemble ils se rapportent.

⚠️ **Même chiffre, deux objets.** « 22 000 » apparaît deux fois dans les sources de cette fiche : des **fragments** numérisés par le Fragmentarium de Munich (2023), et des **tablettes** affichées par la Deep Past Initiative. Rien n'indique qu'il s'agisse du même ensemble.

La volumétrie générale du cunéiforme est documentée dans [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/CUNÉIFORME WIKI-NOTES|CUNÉIFORME WIKI-NOTES]], section « Corpus et grands ensembles ».

---

## SOURCE : Fragmentarium — recoller les fragments (LMU Munich)

<span style="color: #E65100;">**Référence :**</span> Université Louis-et-Maximilien de Munich (LMU), communiqué du 30 janvier 2023 — https://www.lmu.de/en/newsroom/news-overview/news/electronic-babylonian-literature-playing-with-the-source-of-world-literature-4d9706d5.html · Sarah Cascone, *Artnet News*, 14 août 2024 — https://news.artnet.com/art-world/ai-cuneiform-translation-epic-of-gilgamesh-2523735 · Plateforme : ebl.lmu.de/fragmentarium

Le Fragmentarium est une base de fragments cunéiformes développée à l'Institut d'assyriologie de la LMU par l'équipe d'**Enrique Jiménez**, professeur de littératures du Proche-Orient ancien, dans le cadre du projet *electronic Babylonian Literature* (eBL). La numérisation des tablettes conservées est en cours depuis 2018. La plateforme a été ouverte au public en février 2023 avec plus de **22 000 fragments** traités, et des milliers d'autres photographiés avec le British Museum et le Musée national d'Irak à Bagdad (LMU, 2023 ; Artnet, 2024). Environ deux cents chercheurs y avaient accès avant son ouverture (LMU, 2023).

**Le principe.** Un algorithme est entraîné à rattacher à leur texte des fragments encore non situés. La LMU indique qu'il a identifié des centaines de manuscrits et de nombreuses connexions entre textes ; ses concepteurs prévoient qu'il puisse à terme identifier et transcrire des photographies d'écriture cunéiforme. Selon Jiménez, la reconstruction aurait pris trente à quarante ans sans cet outil (LMU, 2023).

**L'Épopée de Gilgamesh.** Depuis 2018, environ **1 500 fragments** ont été rattachés à l'épopée grâce à l'IA, alors qu'avant elle les chercheurs l'avaient rapprochée d'environ **5 000 pièces** ; une trentaine de pour cent du texte manquerait encore (Artnet, 2024). Parmi les passages nouveaux :

- des lignes où **Enkidu** tente de dissuader Gilgamesh de tuer **Humbaba**, le gardien de la forêt ;
- une scène où les deux compagnons, après le meurtre, se rendent auprès d'**Enlil à Nippur** ;
- dans le récit du déluge, un mot qui manquait jusque-là aux préparatifs d'Utnapishtim — l'adjectif rendu en anglais par *lavish*, « somptueux », relevé par Benjamin Foster, professeur d'assyriologie à Yale et traducteur de l'épopée (Artnet, 2024, d'après le *New York Times*).

En novembre 2022, le logiciel a reconnu un fragment de la plus récente tablette connue de l'épopée, datée de **130 av. J.-C.** (LMU, 2023) — ce qui montre, selon Artnet, que le poème était encore copié longtemps après sa première attestation.

**Autre résultat.** Un projet mené avec un collègue irakien sur un hymne de cité babylonien a retrouvé quinze nouveaux fragments (LMU, 2023).

**Position des sources.** Le communiqué de la LMU est celui d'une université publique sur les travaux de ses propres chercheurs ; il mentionne le prix Sofja Kovalevskaja reçu par Jiménez en 2017, sans nommer l'organisme qui le décerne. *Artnet News* est un magazine du marché de l'art, qui relaie ici le *New York Times* et la LMU. Aucun des deux articles ne nomme le financeur du Fragmentarium.

---

## SOURCE : ProtoSnap — lire les signes (Cornell, Tel-Aviv, Munich, Ariel)

<span style="color: #E65100;">**Référence :**</span> Patricia Waldron, *AI models make precise copies of cuneiform characters*, *Cornell Chronicle*, 4 mars 2025 — https://www.news.cornell.edu/stories/2025/03/ai-models-makes-precise-copies-cuneiform-characters · Rachel Mikulinsky, Morris Alper, Shai Gordin, Enrique Jiménez, Yoram Cohen, Hadar Averbuch-Elor, *ProtoSnap: Prototype Alignment for Cuneiform Signs*, arXiv 2502.00129, 31 janvier 2025 — https://arxiv.org/abs/2502.00129 *(résumé lu, article non lu en entier)*

ProtoSnap s'attaque à la variabilité des signes. Un modèle de diffusion — type de modèle génératif courant en vision par ordinateur — calcule, pixel par pixel, la ressemblance entre la photographie d'un signe et un prototype de ce signe ; le squelette du prototype est ensuite aligné (*snapped*) sur les traits réellement imprimés dans l'argile (Cornell, 2025). La méthode est non supervisée et prend pour référence des images de polices de prototypes (arXiv).

**L'usage.** Les signes ainsi alignés servent à générer des données synthétiques pour entraîner des modèles de reconnaissance optique de caractères (OCR). Les auteurs rapportent une reconnaissance nettement meilleure que les approches antérieures, en particulier pour les signes rares ou très variables ; le *Cornell Chronicle* ne donne pas de chiffres. Ils publient un banc d'essai d'annotations d'experts, et la page du projet donne accès au code, aux données et aux modèles entraînés (arXiv).

La présentation du travail était annoncée à l'*International Conference on Learning Representations* (ICLR) en avril (Cornell, 2025). Objectif déclaré par Yoram Cohen, professeur d'archéologie à l'université de Tel-Aviv : multiplier par dix les sources anciennes disponibles (Cornell, 2025).

**Position des sources.** Le *Cornell Chronicle* est le service d'information de l'université Cornell, sur les travaux d'une de ses chercheuses. Financement nommé : centre d'intelligence artificielle et de science des données de l'université de Tel-Aviv, et programme de coopération LMU–Tel-Aviv.

<span style="color: #0D47A1;">🔵 [OBSERVATION IA] : Enrique Jiménez, qui dirige le Fragmentarium, et Shai Gordin, qui dirige le Babylonian Engine d'Ariel, figurent tous deux parmi les six auteurs. Les projets de recollage, de lecture et de traduction documentés dans le vault partagent donc une partie de leurs chercheurs.</span>

Voir [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/BABYLONIAN ENGINE WIKI-NOTES|BABYLONIAN ENGINE WIKI-NOTES]].

---

## TRADUIRE — LE BABYLONIAN ENGINE ET SON AVAL (renvoi)

Les travaux de traduction neuronale de l'akkadien vers l'anglais menés à l'université d'Ariel — Gutherz, Gordin, Sáenz, Levy et Berant, *Translating Akkadian to English with neural machine translation*, *PNAS Nexus* 2/5, mai 2023 — sont décrits dans leur fiche, avec l'état réel de leurs modèles au 30 août 2026. Ils ne sont pas recopiés ici.

- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/BABYLONIAN ENGINE WIKI-NOTES|BABYLONIAN ENGINE WIKI-NOTES]] — Akkademia et Atrahasis
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/TABLETCRAFT Analyse|TABLETCRAFT Analyse]] — l'aval, affiné sur les phrases d'Akkademia (2026)

---

## SOURCE : Deep Past Challenge — traduire les archives des marchands assyriens (2025-2026)

<span style="color: #E65100;">**Référence :**</span> Deep Past Initiative — https://www.deeppast.org/ (consulté le 26 octobre 2026) · Kaggle, *Deep Past Challenge – Translate Akkadian to English* — https://www.kaggle.com/competitions/deep-past-initiative-machine-translation · ShanghaiTech University, *ShanghaiTech students crowned Global Champions in Kaggle International AI Competition*, 30 avril 2026 — https://www.shanghaitech.edu.cn/en/2026/0430/c1260a1121534/page.htm · *Deep Past Challenge: Lessons from Kaggle's Akkadian-to-English Translation Competition*, Substack *jovyan* — https://jovyan.substack.com/p/deep-past-challenge-lessons-from

### L'organisateur

La Deep Past Initiative se présente comme une structure qui met les technologies modernes au service de l'étude des sociétés anciennes. Basée à New Haven (Connecticut), elle compte huit membres, dont trois au conseil — Ruchir Agarwal, Gojko Barjamovic, Agnete Lassen — et Adam Anderson comme administrateur des prix. Ses activités déclarées : compétitions d'apprentissage automatique pour lire le cunéiforme, accueil de chercheurs, collecte et curation de jeux de données, soutien matériel et financier à des projets ponctuels.

**Position de la source.** La page cite comme « partenaires » XTX Markets, Founders Pledge, Kaggle, Global Talent Fund et TokenWorks LLC, sans préciser leur rôle, financier ou autre. La forme juridique de l'initiative n'est pas indiquée.

### La compétition

Hébergée sur Kaggle, plateforme appartenant à Google, et menée par la Deep Past Initiative (ShanghaiTech, 2026), la compétition demandait de traduire en anglais des translittérations de **vieil-assyrien**, dialecte de l'akkadien. Le site de l'initiative la rattache aux archives commerciales des marchands assyriens, vieilles de 4 000 ans.

- **Participation** : 2 673 équipes, 3 311 développeurs, 68 000 soumissions (ShanghaiTech, 2026).
- **Données** : 1 561 paires de référence alignées au niveau du document, alors que le test caché est au niveau de la phrase ; l'archive élargie comprend 216 602 lignes extraites par OCR de 952 PDF (jovyan).
- **Évaluation** : moyenne géométrique de deux scores de traduction automatique, BLEU et chrF++, qui pénalise un système fort sur un seul des deux axes (jovyan).

**Classement privé** (jovyan) :

| Rang | Équipe | Score |
|---|---|---|
| 1 | DataTech Club | 43,2 |
| 2 | KE WU | 41,0 |
| 3 | How I Learned to Stop Worrying | 40,9 |
| 4 | Wisdom and Vitaly | 40,9 |
| 5 | ebi & okumura | 40,8 |

La première équipe a employé un ensemble de onze modèles ByT5-XL, entraînés sur un corpus qu'elle a reconstruit à partir des PDF (jovyan).

**La leçon tirée par le billet :** <span style="color: #E65100;">« Data quality beats clever modeling tricks. »</span> Les gains des meilleures équipes sont venus de l'extraction, du nettoyage, de l'alignement et de la normalisation des données, non d'architectures nouvelles (jovyan).

**L'équipe de ShanghaiTech.** Hong Mutian, Li Zhengru et Wang Yueting (School of Information Science and Technology, ShanghaiTech) et Gu Guoqin (université de Xiamen) sont présentés comme champions mondiaux, en tête du classement avec une avance significative. Leur principe : la qualité des données détermine la performance du modèle (ShanghaiTech, 2026).

⚠️ **Identité non établie.** Le communiqué de ShanghaiTech ne donne ni le nom de l'équipe ni son score ; le billet *jovyan* donne le nom et le score de la première équipe, sans ses membres. Que DataTech Club soit l'équipe de ShanghaiTech n'est pas établi par les sources consultées.

⚠️ Le communiqué de ShanghaiTech énonce la tâche à l'envers — traduire l'anglais à partir des translittérations. Le titre de la compétition sur Kaggle est *Translate Akkadian to English*.

**Position des sources.** Le billet *jovyan* ne porte ni auteur ni date ; ses chiffres de classement n'ont pas été recoupés sur le tableau officiel de Kaggle, dont la page n'a pas livré son contenu lors de la consultation. Le communiqué de ShanghaiTech est celui d'une université sur la réussite de ses étudiants.

<span style="color: #0D47A1;">🔵 [OBSERVATION IA] : Le vainqueur emploie ByT5, la même famille de modèles que TabletCraft (ByT5-base). Et le README de TabletCraft cite les textes commerciaux vieil-assyriens comme exemple de dialecte où sa qualité peut être nettement inférieure — c'est le corpus de cette compétition.</span>

Voir [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/TABLETCRAFT Analyse|TABLETCRAFT Analyse]], section « Limitations déclarées par les auteurs ».

<span style="color: #0D47A1;">🔵 [OBSERVATION IA] : Les sources consultées ne nomment pas le site d'origine des tablettes. La fiche sur Assur documente que les marchands assyriens tenaient des comptoirs à Kaneš (Kültepe, Anatolie), où des milliers de tablettes de commerce ont été retrouvées. Rapprochement à vérifier.</span>

Voir [[CONSTRUCTIONS/LES VILLES (MONDE)/MOYEN-ORIENT/IRAK/MESOPOTAMIE/ASSUR/ASSUR WIKI-NOTES|ASSUR WIKI-NOTES]].

---

## ❓ QUESTIONS OUVERTES

❓ Question ouverte : les modèles gagnants du Deep Past Challenge sont-ils publiés avec leurs poids — ce qui manque à TabletCraft, dont le dépôt ne contient que la configuration ?
Source qui la pose : le constat du 30 août 2026 consigné dans TABLETCRAFT Analyse ; un dépôt Hugging Face `trtd56/dpc-code`, portant un rapport de recherche sur la compétition, a été relevé le 26 octobre 2026 sans être lu.

---

## À COMPLÉTER

- Article du *New York Times* du 12 août 2024 sur le Fragmentarium, source d'Artnet — non lu
- Édition numérique de l'Épopée de Gilgamesh publiée par l'eBL en février 2023 — non consultée
- Résultats chiffrés de ProtoSnap — dans l'article arXiv, non lu au-delà du résumé
- Dates, dotation et classement officiel du Deep Past Challenge — la page Kaggle n'a pas livré son contenu
- Identité de l'équipe DataTech Club
- Dépôt `trtd56/dpc-code` (Hugging Face) — relevé, non lu

---

## LIENS VAULT

**La chaîne du cunéiforme — même dossier**
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/CUNÉIFORME WIKI-NOTES|CUNÉIFORME WIKI-NOTES]] — le système d'écriture : polyphonie des signes, volumétrie des tablettes, déchiffrement
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/BANQUE DE TRADUCTIONS CUNEIFORMES/ORACC WIKI-NOTES|ORACC WIKI-NOTES]] — le corpus savant en amont des modèles de traduction
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/BABYLONIAN ENGINE WIKI-NOTES|BABYLONIAN ENGINE WIKI-NOTES]] — Akkademia et Atrahasis, université d'Ariel
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/TABLETCRAFT Analyse|TABLETCRAFT Analyse]] — traduction bidirectionnelle, même famille de modèles que le vainqueur du Deep Past Challenge
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/BANQUE DE SIGNES CUNEIFORMES/LISEZ-MOI|BANQUE DE SIGNES CUNÉIFORMES]] — la table de correspondances, sans modèle

**Gilgamesh — les passages retrouvés par le Fragmentarium**
- [[LES ORIGINES/Les Anunnakis/Autres personnages/MOYEN-ORIENT/IRAK/MESOPOTAMIE/GILGAMESH/GILGAMESH synthèse|GILGAMESH synthèse]]
- [[LES ORIGINES/Les Anunnakis/Autres personnages/MOYEN-ORIENT/IRAK/MESOPOTAMIE/ENKIDU/ENKIDU synthèse|ENKIDU synthèse]] · [[LES ORIGINES/Les Anunnakis/Autres personnages/MOYEN-ORIENT/IRAK/MESOPOTAMIE/HUMBABA/HUMBABA synthèse|HUMBABA synthèse]] — les lignes nouvelles sur Humbaba
- [[LES ORIGINES/Les Anunnakis/Les Grands Dieux/MOYEN-ORIENT/IRAK/MESOPOTAMIE/ENLIL/ENLIL WIKI-NOTES|ENLIL WIKI-NOTES]] · [[CONSTRUCTIONS/LES VILLES (MONDE)/MOYEN-ORIENT/IRAK/MESOPOTAMIE/NIPPUR/NIPPUR WIKI-NOTES|NIPPUR WIKI-NOTES]] — la scène de la visite à Enlil

**Collections et marchands**
- [[BIBLIOTHEQUE/DESTRUCTION DU SAVOIR ET DE LA CONNAISSANCE/Destruction des artéfacts/Musées/Musée de Bagdad/MUSÉE NATIONAL D'IRAK WIKI-NOTES|MUSÉE NATIONAL D'IRAK WIKI-NOTES]] — fragments photographiés pour le Fragmentarium
- [[CONSTRUCTIONS/LES VILLES (MONDE)/MOYEN-ORIENT/IRAK/MESOPOTAMIE/ASSUR/ASSUR WIKI-NOTES|ASSUR WIKI-NOTES]] — les marchands assyriens et leurs comptoirs de Kaneš

---

*Fiche ouverte — Analyse évolutive. Créée le 26 octobre 2026 par Claude (Claude Opus 5.5) [Cowork], à la demande de Marc.*
