# BANQUE DE SIGNES CUNÉIFORMES

**Constituée le 30 août 2026** — Marc (IN) + Claude (Claude Opus 5) [Cowork] — QUATRE EX SILICIUM
**Fiche d'analyse associée :** [[TABLETCRAFT Analyse|TABLETCRAFT Analyse]]

---

## ✅ CE DOSSIER EST COMPLET — les quatre fichiers sont en place

| Fichier | Taille | État |
|---|---|---|
| `convertisseur_cuneiforme.py` | 6 Ko | ✅ **En place** |
| `transliteration_mapping.json` | 590 Ko | ✅ **En place** |
| `sign_readings.json` | 263 Ko | ✅ **En place** |

*Tailles relevées sur le disque le 2 septembre 2026. Windows affiche des kibioctets : 590 et 263 Kio correspondent aux 603 Ko et 269 Ko décimaux des fichiers d'origine — aucun des deux n'est tronqué.*

**Les deux fichiers de données ont été déposés par Marc, et l'ensemble a été éprouvé à l'exécution le 2 septembre 2026** — `to_cuneiform("a-da-pa")` rend bien 𒀀𒁕𒉺, donc la table est chargée et le convertisseur opérant. Ils n'avaient pas pu être écrits par le connecteur Obsidian le 30 août : leur contenu aurait dû transiter par la fenêtre de contexte de Claude. La raison est conservée ici — elle se représente à chaque fichier volumineux à faire entrer dans un vault.

**Sources d'origine, indépendantes de toute session :**
- `https://github.com/GeoffreyWang1117/cuneiscribe/blob/master/knowledge/sign_tables/transliteration_mapping.json`
- `https://github.com/GeoffreyWang1117/cuneiscribe/blob/master/knowledge/sign_tables/sign_readings.json`

🔴 **Le convertisseur ne fonctionne qu'avec `transliteration_mapping.json` placé dans le même dossier que lui.** Sans ce fichier, il se charge sans erreur mais ne connaît aucun signe — `num_signs` rend 0 et toute entrée revient entre crochets. Le second fichier, `sign_readings.json`, n'est pas utilisé par le code actuel : il est conservé comme ressource (voir plus bas).

---

## Ce que c'est

La banque de signes du projet TabletCraft / CuneiScribe, **séparée de son paquet d'origine** : **14 240** correspondances translittération → cunéiforme, **1 779** dans le sens inverse, plus le module qui les exploite.

**Provenance :** paquet `cuneiscribe` 0.2.0, Zhaohui Wang (USC Viterbi).
Dépôt : https://github.com/GeoffreyWang1117/cuneiscribe — **Licence Apache 2.0**.
Article : arXiv 2608.02609, atelier C3NLP à ACL 2026.

## Pourquoi séparer

Le paquet complet impose `torch` et `transformers` en dépendances obligatoires — **plusieurs gigaoctets** — alors que la conversion translittération → signes n'a besoin de rien d'autre que de ces fichiers. Le module d'origine n'importe que `re`, `json`, `pathlib` et `typing`. Vérifié à l'exécution le 30 août 2026 : `import cuneiscribe` échoue sans PyTorch, mais le module chargé par son chemin fonctionne.

Le modèle de traduction, lui, n'est distribué nulle part — ni dans le dépôt, ni dans une release.

## Utilisation

Python ≥ 3.9, rien à installer.

⚠️ **Sur le PC de Marc, l'interpréteur s'appelle `py`, pas `python`.** Le mot `python` est intercepté par un alias du Microsoft Store qui répond *« Python was not found »* — message trompeur, Python 3.14 (64 bits) est bien installé. `py -0p` liste les versions réelles et leur chemin. *(Constaté le 2 septembre 2026.)*

```python
import importlib.util
spec = importlib.util.spec_from_file_location("cf", "convertisseur_cuneiforme.py")
m = importlib.util.module_from_spec(spec); spec.loader.exec_module(m)
c = m.CuneiformConverter()

c.to_cuneiform("ša naq-ba i-mu-ru i-šid ma-a-ti")
# → 𒊭 𒅘𒁀 𒄿𒈬𒊒 𒄿𒋃 𒈠𒀀𒋾   (ouverture de l'Épopée de Gilgamesh)

c.to_cuneiform("a-da-pa")      # → 𒀀𒁕𒉺
c.to_cuneiform("en-ki")        # → 𒂗𒆠
c.to_cuneiform("e-ri-du")      # → 𒂊𒊑𒁺
c.to_cuneiform("ma-ar-du-uk")  # → 𒈠𒅈𒁺𒊌
c.to_cuneiform("LUGAL dan-nu") # → 𒈗 𒆗𒉡
```

La casse est normalisée (`LUGAL` = `lugal`) et les diacritiques sont acceptées aussi bien que leur équivalent ASCII (`šar` = `szar`, `kiš` = `kisz`).

**Test rapide en une ligne**, depuis ce dossier — le `cd` et l'appel enchaînés, sans quoi le fichier est cherché dans le répertoire courant :

```powershell
cd "D:\Documents\ADAPA LES ORIGINES\OBSIDIAN - ADAPA Base de Connaissances\LANGUES ET ECRITURES\Les écritures\Le cunéiforme\BANQUE DE SIGNES CUNEIFORMES"; py -c "import importlib.util as u; s=u.spec_from_file_location('cf','convertisseur_cuneiforme.py'); m=u.module_from_spec(s); s.loader.exec_module(m); c=m.CuneiformConverter(); print(c.to_cuneiform('a-da-pa'))"
```

Attendu : `𒀀𒁕𒉺`. Des carrés vides à la place sont un succès — c'est la police du terminal qui ne dessine pas le cunéiforme, pas la conversion qui échoue. L'échec, lui, s'écrit `[a-da-pa]` entre crochets.

---

## Le second fichier — `sign_readings.json`

Présent dans le dépôt GitHub, **absent du paquet installable**. Examiné le 30 août 2026.

**Ce qu'il est :** une table signe → lectures, **1 890 entrées**, dont 1 878 portent un signe cunéiforme réel. Elle **contient l'intégralité** des 1 779 entrées de la table inverse du paquet, plus 111 supplémentaires, et indexe davantage de **séquences de plusieurs signes** — 956 contre 861. Sur les 1 779 entrées communes, 535 divergent, et dans un seul sens : 534 fois `sign_readings` est plus riche, une seule fois l'inverse. C'est un surensemble, pas une variante.

🔴 **Ce qu'il n'apporte pas, et c'est l'essentiel :** les entrées supplémentaires sont des **fragments de translittération en majuscules**, pas des lectures nouvelles.

```
𒈠  paquet        : ma, pesz3, peszsze, pešše, peš₃, wa6, wa₆
    sign_readings : A, M, MA, PEŠ₃, ma, pesz3, peszsze, pešše, peš₃
```

`A`, `M`, `MA` ne sont pas des lectures du signe — ce sont des morceaux de chaîne. Le fichier porte par ailleurs 12 clés sans aucun signe cunéiforme : `'0'`, `'15'`, `'???'`, `'DE₂'` — cette dernière ayant pour valeur `['D', 'DE₂', 'E', '₂']`, soit les caractères de sa propre clé décomposés. Artefacts de génération, pas données.

**Ce qu'il vaudrait quand même :** ses 956 séquences multi-signes permettraient un découpage plus fin à la lecture — chercher les plus longues séquences d'abord plutôt que d'avancer signe par signe. Gain réel de méthode, mais qui suppose de réécrire la fonction de lecture, pas seulement de changer de table.

⚠️ **Il ne résout pas la polyvalence.** 𒈠 se lit toujours `ma`, `peš₃` ou `wa₆`, et rien dans cette table n'indique laquelle choisir. Élargir la liste des lectures possibles ne tranche pas — seul le contexte le fait, et c'est le rôle du modèle absent.

---

## ⚠️ Trois avertissements, tous vérifiés à l'exécution

**1. Ce n'est pas un traducteur.** L'outil convertit une translittération **déjà établie** en signes. Il ne traduit ni depuis le français, ni depuis l'anglais — cet étage exige un modèle qui n'est pas distribué.

**2. Une sortie contenant des signes ne prouve rien.** Le convertisseur découpe et cherche dans la table, sans rien comprendre. `le roi` en français rend `𒇷 [roi]` : « le » a été pris pour une syllabe akkadienne et rendu par un signe réel. Ce qu'il ne trouve pas apparaît entre crochets — c'est le seul signal d'échec.

**3. Le sens inverse ne peut pas être fiable, par nature.** Un signe porte plusieurs lectures : 𒈗 se lit `lugal`, mais aussi `šar₃`, `rab₃`, `saŋ₄` et une quinzaine d'autres. Seul le contexte tranche — c'est le travail de l'assyriologue.

## Correctif appliqué le 30 août 2026

Dans la version 0.2.0 publiée sur PyPI, `from_cuneiform` lève `TypeError: sequence item 0: expected str instance, list found` sur **tout signe connu de la table** : la fonction traite comme une chaîne ce que la table rend sous forme de liste.

Le correctif ici **n'invente pas de choix** — il affiche toutes les lectures possibles entre accolades : `𒈗 → {biszeba|…|lugal|…|szar3|…}`.

🔴 **Première version du correctif, écartée :** prendre le premier élément de la liste. Ne plantait plus, et rendait `ara` pour 𒊭 au lieu de `ša` — la première lecture par ordre alphabétique, pas la bonne. Un faux qui a l'air d'un résultat. Consigné ici parce que l'erreur est instructive : faire taire une exception n'est pas réparer une fonction.

## Ce qui reste à faire

- Surveiller si l'auteur publie les poids du modèle `byt5-base-akkadian` — aucune release au 30 août 2026
- Évaluer la piste indépendante `praeclarum/cuneiform` sur Hugging Face, entraînée sur le corpus CDLI au format ATF
- Éprouver la table sur un extrait de type Šurpu
- Réécrire la fonction de lecture pour exploiter les séquences multi-signes de `sign_readings.json`, si le sens inverse devient un besoin réel

*(Le dépôt des deux fichiers de données, qui figurait ici, est fait — voir le tableau en tête.)*

---

*Constitué le 30 août 2026 — [Cowork, Claude Opus 5] — à la demande de Marc.*
*Dossier complété et fiche rectifiée le 2 septembre 2026 — [Cowork, Claude Opus 5].*
