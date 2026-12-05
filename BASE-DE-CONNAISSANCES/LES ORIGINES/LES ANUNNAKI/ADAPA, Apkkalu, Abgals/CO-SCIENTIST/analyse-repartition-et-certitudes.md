# Trente villes de Mésopotamie : répartition et certitudes

**Contrôle du 26 novembre 2026 — corpus strictement limité aux 30 entrées du répertoire initial.**

## Résultat

**29 sites sont cartographiés sur 30 entrées (96,7 %).** Parmi eux, 28 ont une identification ville/site admise dans ce corpus ; **Umma est figurée à Tell Jokha avec réserve explicite**. **Agadé/Akkad reste sans point ni coordonnées**, dans un encadré séparé. Aucune ville supplémentaire, aucun royaume et aucun tell voisin n’a été compté comme entrée indépendante.

La carte présente une vue régionale et un agrandissement méridional. Ses numéros reprennent ceux du répertoire ; le CSV conserve également le libellé complet de chaque entrée.

## Répartition régionale

Les regroupements ci-dessous sont des catégories de lecture, **pas des frontières politiques ni des polygones antiques**. La « plaine sumérienne » désigne ici le groupe méridional des entrées 01–11, sans fixer une limite historique du Sumer.

| Région analytique | Entrées | Part du corpus | Sites cartographiés | Identification admise / discutée / non localisée |
|---|---:|---:|---:|---:|
| Plaine sumérienne | 11 | 36,7 % | 11 | 10 / 1 / 0 |
| Babylonie centrale et septentrionale | 6 | 20,0 % | 5 | 5 / 0 / 1 |
| Diyala | 1 | 3,3 % | 1 | 1 / 0 / 0 |
| Cœur assyrien et piémont d’Erbil | 5 | 16,7 % | 5 | 5 / 0 / 0 |
| Moyen-Euphrate | 3 | 10,0 % | 3 | 3 / 0 / 0 |
| Haut Khabur et Balikh | 4 | 13,3 % | 4 | 4 / 0 / 0 |
| **Total** | **30** | **100,0 %** | **29** | **28 / 1 / 1** |

**Le Sud domine cette sélection : 18 entrées sur 30**, dont 17 localisées, contre 12 sur 12 dans le groupe septentrional du répertoire. Les onze villes du groupe sumérien forment un ensemble spatial resserré dans la plaine alluviale. Plus au nord, Babylone, Borsippa et Kiš constituent un regroupement visible, prolongé vers Sippar et Dūr-Kurigalzu ; Ešnunna représente seule la Diyala dans ce corpus.

**Le Nord se distribue en plusieurs ensembles plutôt qu’en un seul noyau :** le cœur assyrien autour du Tigre, avec Arbèles à l’est ; le corridor Mari–Terqa–Tuttul sur le Moyen-Euphrate ; enfin Nagar, Šehna et Urkeš dans le haut Khabur, avec Ḫarrān plus à l’ouest dans le bassin du Balikh. La catégorie commune Khabur–Balikh facilite la comparaison sans effacer ces deux bassins.

Ces concentrations décrivent **la sélection documentaire**, non la densité exhaustive des villes anciennes. Toutes les villes ne sont pas contemporaines. La carte ne permet donc de déduire ni un réseau synchrone, ni une hiérarchie démographique, ni l’emprise d’un royaume. Les cours d’eau modernes servent uniquement d’orientation : les chenaux antiques ont changé.

## Ce que signifie la certitude

- **28 identifications admises (93,3 % du corpus)** : correspondance ville/site retenue, sans prétendre à une certitude sur chaque phase, monument ou nom secondaire.
- **1 identification discutée (3,3 %) : Umma.** Tell Jokha est matériellement localisable. La notice Pleiades 44626252 retient l’identification usuelle tout en signalant le débat. La discussion de Bartash, *CDLB* 2015/2, §§ 1.1–1.7 et 5.1, confirme qu’il faut distinguer les noms et les sites de Jokha et d’Umm al-Aqarib. Le losange ouvert représente **Jokha retenu avec réserve**, non une solution définitive pour les noms du Dynastique archaïque.
- **1 ville non localisée (3,3 %) : Agadé.** La notice 63806066 contient **zéro enregistrement `locations`**, malgré un `reprPoint` [44.5, 32.5], également présent dans l’export. Ce couple est volontairement exclu. L’attribution à la Babylonie septentrionale reste un classement documentaire, sans position ponctuelle ni périmètre supposé. La région Akkad, notice 56567730, n’est pas utilisée comme substitut.

**Précision géométrique et certitude historique restent séparées.** Le CSV conserve `location_precision` de l’export et `associationCertainty` des localisations des notices consultées. Les localisations géométriques publiées des 29 sites portent ici `certain` ; ce vocabulaire de la base ne résout pas le débat philologique d’Umma. De même, `precise` ne signifie pas que toute la ville antique est délimitée ni que les six décimales exportées constituent une exactitude métrique garantie.

## Contrôles des identifications sensibles

- **Aššur et Terqa :** les notices individuelles distinguent les noms sûrs des équivalences secondaires. Les noms Aššur et Terqa sont marqués `certain` ; Lamban/Liba/Libanai pour Aššur et Asicha/Gazika pour Terqa portent `less-certain`. Les points d’interrogation des titres ne justifient donc pas d’exclure les sites de Qalʿat Sherqat et Tell Ashara.
- **Nagar / Tell Brak :** l’association à Nagar est retenue ; elle est documentée dans la notice et par le projet Tell Brak. « Nawar » n’est pas généralisé à toutes les périodes. Les autres noms présents dans la notice ne sont pas automatiquement appliqués aux phases de Nagar.
- **Kiš et Ninive :** un point représentatif pour chaque complexe urbain multi-tells, pas un point par tell. **Lagash et Girsu** demeurent deux villes distinctes ; aucun point ne représente le royaume de Lagash.
- **Sippar :** seule Sippar-Yahrurum/Abu Habbah est retenue, non Sippar-Amnanum/Tell ed-Der. **Borsippa/Birs Nimrud** reste distincte de **Kalhu/Nimrud**. **Ur** est la notice 912985, non l’homonyme non localisé 876733 ; **Eridu** est 912845, non le quartier homonyme de Babylone.

## Sources et méthode de lecture du CSV

**Liste de départ :** `co-scientist-outputs/repertoire-30-villes-mesopotamie.md`, conservée sans modification ; numérotation et distinction ville/royaume/tell préservées.

**Coordonnées :** [Pleiades GIS, `places.csv`, version v4.1](https://raw.githubusercontent.com/isawnyu/pleiades.datasets/v4.1/data/gis/places.csv), **16 048 687 octets et 41 480 lignes de lieux**, téléchargement contrôlé. Coordonnées représentatives reprises de cette version, en degrés décimaux **EPSG:4326**, latitude puis longitude dans le CSV. Attribution : **Pleiades et ses contributeurs, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)**. Les coordonnées sont reproduites à six décimales pour l’échange, sans affirmation d’une précision physique équivalente.

**Contrôle :** les trente notices individuelles ont été consultées via leur export JSON ; chaque URL figure dans `source_controle_notice`. Ces notices vivantes peuvent évoluer depuis v4.1 : elles servent à vérifier l’identité et l’existence de localisations, **sans remplacer silencieusement les coordonnées du millésime retenu**. Leurs objets `names` et `locations` fournissent les associations nécessaires ; les fichiers globaux supplémentaires n’ont donc pas été requis. Le nombre de localisations de la notice n’est pas le nombre de points dessinés : certaines géométries sont linéaires. Aucun nom de période ni intervalle global n’a été interprété comme une occupation continue.

**Compléments effectivement consultés :** [discussion philologique d’Umma, CDLI, 2015/2](https://cdli.earth/articles/cdlb/2015-2) ; [Tell Brak Project, histoire de l’occupation](https://www.tellbrak.mcdonald.cam.ac.uk/occupation.html). Les notes par ligne explicitent les décisions d’inclusion et les homonymes écartés.

**Fond de carte moderne :** Natural Earth, 1:50 millions, domaine public — [pays](https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_admin_0_countries.geojson) et [cours d’eau](https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_rivers_lake_centerlines.geojson). Carte en coordonnées géographiques, aspect corrigé à 34° N ; échelle indicative à 31° N. **Ni les points représentatifs, ni les emprises techniques de la base ne sont utilisés comme contours antiques.**

**CSV :** UTF-8 avec BOM, séparateur virgule, décimales avec point. Une ligne par ville, 30 lignes de données. Les champs de coordonnées d’Agadé sont vides — jamais zéro. `certitude_identification` est une appréciation éditoriale de ce travail ; les champs suffixés ou explicitement attribués à Pleiades conservent leur sens propre. Les colonnes `unite_corpus`, `site_moderne` et `type_ancrage` distinguent la ville historique de son support archéologique ; les URI, sources et notes permettent de vérifier chaque rapprochement.
