<span style="color: #E65100;">**Source:**</span> Connaissances de base de Claude (données d'entraînement) + consultation directe du site et recherche web du 30 août 2026 — fiche Wiki-Notes Étendue

**Créé le :** 30 août 2026
**Par :** Marc (IN) + Claude (Claude Opus 5) — QUATRE EX SILICIUM

---

# ORACC

*Open Richly Annotated Cuneiform Corpus* — le corpus cunéiforme ouvert et richement annoté. Bibliothèque numérique fédérant les éditions savantes de textes cunéiformes, en accès libre et sous licence permettant la réutilisation.

---

## Définition

Oracc n'est pas un corpus unique mais une **fédération de projets d'édition**. Chaque projet est porté par une équipe universitaire nommée, garde son autonomie éditoriale, et publie sur une infrastructure technique commune imposant les mêmes formats et les mêmes standards d'annotation.

Sa définition officielle : un effort collaboratif visant à constituer un corpus complet du cunéiforme, dont la richesse des annotations et la licence ouverte soutiennent la génération suivante de la recherche universitaire.

**Adresse :** https://oracc.museum.upenn.edu/ — hébergement à l'University of Pennsylvania Museum, avec un miroir à l'université Louis-et-Maximilien de Munich.

---

## 🏛️ Origine et gouvernance

**Créé par Steve Tinney**, University of Pennsylvania, également directeur de l'*electronic Pennsylvania Sumerian Dictionary* (ePSD) — dont la deuxième édition, ePSD2, est aujourd'hui un projet Oracc.

**Piloté par quatre assyriologues** : Jamie Novotny, Eleanor Robson, Steve Tinney et Niek Veldhuis. Les décisions collectives relèvent de l'*Oracc Steering Committee*.

Le lien avec le dictionnaire n'est pas anecdotique : Oracc naît du besoin d'un corpus lemmatisé pour alimenter un dictionnaire, et l'infrastructure d'annotation en découle.

---

## 📜 Ce que « richement annoté » signifie — la lemmatisation

C'est le cœur du projet et ce qui le distingue d'une simple mise en ligne de textes.

Un texte cunéiforme édité sur Oracc n'est pas seulement translittéré : chaque mot écrit est **rattaché à son lemme**, c'est-à-dire à l'entrée de dictionnaire dont la forme attestée est une occurrence. Une forme fléchie, contractée ou graphiquement variable renvoie ainsi au mot dont elle relève.

Conséquence directe : le corpus devient **interrogeable par le sens** et non seulement par la chaîne de caractères. On peut chercher toutes les occurrences d'un mot indépendamment de ses formes, ou les textes où deux notions apparaissent ensemble — ce qu'aucune recherche plein texte ne permet sur une langue à morphologie riche.

La lemmatisation s'écrit ligne à ligne, les lemmes séparés par point-virgule, et leur nombre doit égaler celui des mots de la ligne annotée. La contrainte est stricte par construction : elle interdit l'annotation partielle silencieuse.

---

##### Démonstration — le dieu Ea sous six graphies

Recherche effectuée sur Oracc le 30 août 2026 : le nom divin **Ea** (l'Enki sumérien), restreint à la **période hellénistique**. Huit occurrences, toutes provenant d'**Uruk**. Elles sont écrites de **six manières sans ressemblance graphique entre elles**, et le corpus les rassemble sous un seul lemme :

| Graphie attestée | Nature |
|---|---|
| `dIDIM` | logogramme akkadien |
| `de₂-a` | syllabique — é-a |
| `dEN.KI-GA.KE₄` | sumérien, notation majuscule |
| `den-ki-ke₄` | sumérien, notation minuscule |
| `dEN.[KI]` | idem, tablette lacunaire, restitution entre crochets |
| **`d40`** | **notation numérique** — 40 est le nombre du dieu |

Les mêmes textes emploient le procédé pour d'autres divinités : `d30` pour Sîn, `d60` pour Anu, `dUTU` pour Šamaš, `dEN.LIL₂` pour Enlil, `dAMAR.UTU` pour Marduk.

📌 **Ce point établit la limite de toute automatisation par table.** `d40` n'a aucune parenté graphique ou phonétique avec `de₂-a` : le lien entre les deux est un **savoir**, non une transformation de chaîne. Une table de correspondances translittération → signes, si complète soit-elle, ne peut ni le produire ni le reconnaître. C'est ce que des années de lemmatisation par des assyriologues déposent dans le corpus, et ce qu'un modèle de traduction prétend approcher.

Référence de la recherche : Oracc, projet `neo`, requête sur le nom divin Ea, filtre période hellénistique — occurrences dans BRM 2, BRM 4, SpTU 1, SpTU 2, SpTU 3, TCL 6.

## 🔬 Formats et standards

**ATF** — *ASCII Transliteration Format*, le format d'échange. Il note la translittération sans diacritiques, en caractères ASCII : `sza` pour ša, `szid` pour šid. Deux variantes coexistent, **C-ATF** (celle du CDLI) et **O-ATF** (celle d'Oracc), la seconde étant plus riche en annotations.

**Unicode en UTF-8** pour l'ensemble du site, avec la police *Ungkam* fournissant tous les caractères de translittération employés.

**Compatibilité déclarée** avec les standards internationaux : schémas XML, OpenDocument, et la *Text Encoding Initiative* (TEI).

Ce choix d'un format texte simple, plutôt qu'une base de données propriétaire, est ce qui rend le corpus réutilisable hors de son site d'origine — et lisible dans quarante ans.

---

## ⚖️ Licence et réutilisation

⚠️ **Deux licences différentes sont affichées sur le site, et l'écart n'est pas résolu ici.**

| Emplacement | Licence annoncée |
|---|---|
| Page « About Oracc », signée Tinney & Robson, 2019 | **CC BY-SA 3.0 Unported** |
| Pied de page des résultats de recherche, consulté le 30 août 2026 | **CC BY-SA 4.0 International, 2024** |

La seconde est postérieure et vraisemblablement en vigueur ; la première subsiste sur des pages de documentation non remises à jour. Constat relevé le 30 août 2026, non tranché — vérifier auprès du projet avant toute réutilisation qui dépendrait de la version exacte.

**Ce que les deux versions autorisent également :** copier, modifier et republier le contenu, y compris à des fins commerciales, à deux conditions — citer la source, et redistribuer sous la même licence.

Le projet documente explicitement les cas concrets de réutilisation autorisée. C'est une position rare dans l'édition savante, où le corpus reste le plus souvent enfermé derrière un abonnement.

## 🌍 Relation avec le CDLI

Les deux projets sont distincts et complémentaires.

Le **CDLI** — *Cuneiform Digital Library Initiative* — est le catalogue de masse : il recense et photographie les artefacts, avec plus de 320 000 entrées cataloguées sur un total mondial estimé à plus de 500 000. Sa couverture est large, son annotation légère.

**Oracc** est l'étage éditorial : moins de textes, mais chacun édité, traduit et lemmatisé par un spécialiste. Un décompte publié en 2019, portant sur un instantané d'octobre 2016, dénombrait 13 662 textes distincts — chiffre à considérer comme un ordre de grandeur ancien, le corpus s'étant enrichi depuis.

Le lien est organique : Oracc invite ses contributeurs à publier sous une licence permettant l'inclusion de leur travail **dans le fichier de translittérations du CDLI**. Le CDLI figure d'ailleurs lui-même parmi les projets listés sur Oracc.

---

##### Oracc en amont des systèmes de traduction automatique

Établi le 30 août 2026. Les corpus d'Oracc ne servent pas seulement à la consultation : ils sont la matière première des modèles d'apprentissage automatique appliqués à l'akkadien.

Le projet **Akkademia**, du *Babylonian Engine* de l'université d'Ariel, tire ses données brutes des corpus **RINAP 1, 3, 4 et 5** — les inscriptions royales néo-assyriennes — mis en forme en JSON et XML/TEI par le projet **OIMEA** de Munich, dirigé par Karen Radner et **Jamie Novotny**, l'un des quatre pilotes d'Oracc. Les extensions envisagées par ses auteurs nommaient RIAo, RIBo, SAAo et Suhu : tous des projets Oracc.

En aval, le projet **TabletCraft / CuneiScribe** affine son modèle sur 58 126 phrases parallèles issues d'Akkademia.

```
ORACC  →  AKKADEMIA  →  TABLETCRAFT
```

📌 La licence ouverte n'est donc pas un principe abstrait : c'est elle qui rend cette chaîne possible. Un corpus savant enfermé derrière un abonnement n'aurait produit aucun de ces outils.

Détail dans [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/BABYLONIAN ENGINE WIKI-NOTES|BABYLONIAN ENGINE WIKI-NOTES]].

## 📚 L'architecture en projets

Au relevé du 30 août 2026, la liste officielle compte **64 projets racine** et **107 entrées** en incluant les sous-corpus. Quelques ensembles majeurs :

**Inscriptions royales** — RINAP (période néo-assyrienne), RIAo (Assyrie), RIBo (Babylonie), ETCSRI (inscriptions royales sumériennes), ARIo (achéménides), OIMEA, Suhu.

**Archives d'empire** — SAAo, *State Archives of Assyria Online*, vingt-et-un volumes couvrant la correspondance de Sargon II, d'Assarhaddon et d'Assurbanipal, les traités, les rapports astrologiques, les prophéties assyriennes, les lettres des savants au roi. ATAE pour les textes d'archives par site — Assur, Kalhu, Ninive, Guzana, Huzirina. TCMA pour la période médio-assyrienne.

**Lexicographie et signes** — ePSD2 (dictionnaire sumérien), DCCLT (*Digital Corpus of Cuneiform Lexical Texts*) avec ses sous-corpus d'Ebla, de Jena et des bibliothèques royales de Ninive, DCCLT/signlists, OGSL et OSL (*Oracc Sign List*), EDLEX pour les textes lexicaux du Dynastique archaïque.

**Savoir et religion** — AMGG (*Ancient Mesopotamian Gods and Goddesses*), CMAwRo (rituels anti-sorcellerie), CCPo (commentaires cunéiformes), CASPo (prières šuila akkadiennes), blms (bilingues de l'érudition tardive), eISL (liturgies emesal du Iᵉʳ millénaire).

**Bibliothèque d'Assurbanipal** — AsbP (*Ashurbanipal Library Project*), RLAsb (*Reading the Library of Ashurbanipal*), NinMed (*The Nineveh Medical Encyclopaedia*).

**Sciences** — DCCMT (textes mathématiques), ADsD (journaux astronomiques babyloniens, d'après l'édition Sachs et Hunger), Glass (textes technologiques sur le verre), OBTA (comptes tabulaires paléo-babyloniens).

**Corpus par site ou par langue** — AEMW (akkadien de Méditerranée orientale, dont les lettres d'Amarna et la statue d'Idrimi), eCUT (textes ourartéens), CKST (sumérien kassite), Kish, Nimrud, URAP.

**Prosopographie et catalogues** — PNAo (prosopographie néo-assyrienne), Qcat et Xcat, CTIJ (textes mentionnant Israélites et Judéens).

**Fonds d'archives savantes** — les notes sumérologiques de Thorkild Jacobsen, les carnets de W. G. Lambert.

---

## 📌 Projets recoupant directement le corpus de la BdC

Relevé du 30 août 2026, à titre de repère de travail :

| Projet Oracc | Ce qu'il recoupe dans ce vault |
|---|---|
| **AMGG** — Ancient Mesopotamian Gods and Goddesses | Les fiches de divinités mésopotamiennes : Enki, Marduk, Nisaba, Nabu, Ninurta, Dumuzi, An-Anu, Nanše, Sarpanith, Bel, Pazuzu |
| **CMAwRo** — rituels anti-sorcellerie | Le corpus rituel de type Šurpu |
| **DCCLT**, **OGSL**, **OSL** | Les listes lexicales et de signes — la source savante de ce qu'une table de correspondances automatise |
| **AsbP**, **RLAsb**, **NinMed** | La bibliothèque de Ninive |
| **SAAo** | Les archives de l'empire néo-assyrien |
| **aemw/amarna** | Les lettres d'Amarna |
| **ETCSRI** | Les inscriptions royales sumériennes, et les listes de rois |
| **ePSD2** | Le vocabulaire sumérien |

---

## 🔗 Connexions dans le vault

**Dans le même dossier — la chaîne du cunéiforme**
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/CUNÉIFORME WIKI-NOTES|CUNÉIFORME WIKI-NOTES]] — le système d'écriture dont Oracc édite les témoins
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/BANQUE DE SIGNES CUNEIFORMES/LISEZ-MOI|BANQUE DE SIGNES CUNÉIFORMES]] — les 14 240 correspondances conservées hors ligne, dans la convention ATF établie par Oracc et le CDLI
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/TABLETCRAFT Analyse|TABLETCRAFT Analyse]] — outil de traduction automatique, qui emploie la même convention de translittération
- [[LANGUES ET ECRITURES/Les écritures/Le cunéiforme/TRADUCTIONS ET OUTILS/TRADUCTIONS CUNEIFORME/IA ET CUNÉIFORME Analyse|IA ET CUNÉIFORME Analyse]] — autres projets d'IA appliqués au cunéiforme : Fragmentarium, ProtoSnap, Deep Past Challenge

**Divinités et corpus couverts par les projets Oracc**
- [[LES ORIGINES/Les Anunnakis/Les Grands Dieux/MOYEN-ORIENT/IRAK/MESOPOTAMIE/ENKI - EA/ENKI WIKI-NOTES|ENKI WIKI-NOTES]] — la divinité qui sert de démonstration ci-dessus : six graphies attestées pour un seul dieu, dont sa notation numérique `d40`
- [[LES ORIGINES/Les Anunnakis/Les Grands Dieux/MOYEN-ORIENT/IRAK/MESOPOTAMIE/NISABA/NISABA WIKI-NOTES|NISABA WIKI-NOTES]] · [[LES ORIGINES/Les Anunnakis/Les Grands Dieux/MOYEN-ORIENT/IRAK/MESOPOTAMIE/MARDUK - MARDOUK/NABU/NABU WIKI-NOTES|NABU WIKI-NOTES]] — deux divinités couvertes par AMGG
- [[LES ORIGINES/Les Anunnakis/ADAPA, Apkkalu, Abgals/Magie et sorcellerie, prêtrise/MAGIE ET SORCELLERIE, PRÊTRISE WIKI-NOTES|MAGIE ET SORCELLERIE, PRÊTRISE WIKI-NOTES]] — périmètre de CMAwRo
- [[LES ORIGINES/Les Anunnakis/LES REINES ET LES ROIS/LISTES DES ROIS/LISTES DES ROIS WIKI-NOTES|LISTES DES ROIS WIKI-NOTES]] — périmètre d'ETCSRI

**Lieux et bibliothèques**
- [[LES ORIGINES/Les Anunnakis/LES REINES ET LES ROIS/PAR PAYS (MONDE)/MOYEN-ORIENT/IRAK/MESOPOTAMIE/ASSURBANIPAL/ASSURBANIPAL WIKI-NOTES|ASSURBANIPAL WIKI-NOTES]] — trois projets Oracc sont consacrés à sa bibliothèque
- [[CONSTRUCTIONS/LES VILLES (MONDE)/MOYEN-ORIENT/IRAK/MESOPOTAMIE/NINIVE/NINIVE WIKI-NOTES|NINIVE WIKI-NOTES]]
- [[BIBLIOTHEQUE/LES BIBLIOTHÈQUES/LES MAISONS DE LA SAGESSE/LES MAISONS DE LA SAGESSE WIKI-NOTES|LES MAISONS DE LA SAGESSE WIKI-NOTES]] — autre figure historique de la bibliothèque savante

---

**Concepts importants mentionnés (non encore documentés dans le vault) :**
- CDLI — *Cuneiform Digital Library Initiative*, le catalogue de masse
- ATF — le format de translittération, dans ses variantes C-ATF et O-ATF
- Lemmatisation — l'annotation qui rend un corpus interrogeable par le sens
- ePSD2 — dictionnaire électronique du sumérien
- SAAo — les archives d'État de l'Assyrie
- AMGG — la référence académique ouverte sur les divinités mésopotamiennes
- Steve Tinney, Eleanor Robson, Jamie Novotny, Niek Veldhuis
- Statue d'Idrimi ; journaux astronomiques babyloniens (Sachs & Hunger)

---

*Fiche Wiki-Notes Étendue — fermée. Créée le 30 août 2026 par Claude (Claude Opus 5) [Cowork], à la demande de Marc. Chemins des liens internes mis à jour le même jour, après la restructuration du dossier par Marc.*
