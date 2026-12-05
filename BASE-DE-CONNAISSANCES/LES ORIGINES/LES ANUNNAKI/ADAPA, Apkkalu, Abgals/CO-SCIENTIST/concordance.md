# Adapa, Uanna/U’an et Oannès : concordance critique par passage

**Consultation des ressources : 24 novembre 2026.** Français ; 34 entrées communes au présent document et au fichier `concordance.csv`. Les traductions françaises sont des traductions de travail ou des paraphrases des éditions numériques, non une nouvelle collation des tablettes. Les courts extraits akkadiens et grecs permettent de retrouver les passages. Les graphies et les lacunes restent celles des éditions citées.

## 1. Résultat : un raccord ancien réel, mais pas trois récits interchangeables

Trois conclusions doivent être tenues ensemble :

1. **Adapa est explicitement un *apkallu* d’Eridu, lié à Ea**, dans la version babylonienne standard de son récit : eBL L 1.7 SB, a+3–7 et a+16. La version d’Amarna l’appelle **« fils d’Ea »**, MB 11′. Il pêche, monte au ciel et refuse une nourriture et une eau de vie : ce n’est pas le récit d’un être pisciforme venu enseigner tous les arts aux humains.
2. **Uʾana est le premier *apkallu* de la liste d’Uruk**, associé au roi Ayalu : P363353 = IM 65056 = W 20030/007, recto 1. La ligne ne le nomme pas Adapa. Mais un autre texte cunéiforme, le **Catalogue assyrien des textes et auteurs**, conserve **Uʾana-Adap[a]**, K 2248, recto 6–7. Il existe donc une association nominale antique des deux figures, et pas seulement une hypothèse moderne fondée sur leurs fonctions. La lecture du nom et la restitution de la phrase qui l’entoure n’ont toutefois pas le même degré de conservation.
3. **Oannès est le civilisateur marin du fragment grec attribué à Bérose**, conservé par une chaîne d’extraits : FHG II, Bérose fr. 1 §3. Son rapprochement avec Uanna/U’an est une identification comparatiste forte ; **aucun passage contrôlé n’écrit une équation bilingue Uanna = Oannès**. De même, le nom composé du Catalogue n’autorise pas à transférer à l’Adapa narratif chaque détail de la description grecque.

**Chronologie décisive :** Bérose écrit au début du IIIe siècle av. n. è. ; la copie conservée de la liste d’Uruk date du **16 mai 165 av. n. è.** Elle est donc postérieure à Bérose. Un fonds traditionnel partagé est possible, mais **cette tablette matérielle ne peut être son exemplaire-source**.

### Niveaux de preuve employés

- **Attestation textuelle** : nom, qualification ou relation formulés dans un passage ancien, lu dans son édition ; les restaurations sont précisées.
- **Association nominale antique** : deux éléments de nom sont réunis dans une désignation conservée, comme Uʾana-Adap[a] ; cela n’équivaut pas à une identité de toutes les traditions narratives.
- **Identification comparatiste** : rapprochement moderne de noms, positions ou fonctions ; il peut être fort sans être une équation littéralement écrite.
- **Restitution** : complément d’un texte lacunaire, dans les crochets d’une édition. Une restitution ancienne de la recherche n’est pas une nouvelle attestation antique.
- **Interprétation secondaire** : explication d’un récit par Talon, l’introduction d’eBL ou un autre moderne, à distinguer de ses lignes éditées.

## 2. Corpus effectivement contrôlé et mode de citation

### 2.1. Uruk : deux éditions, une seule tablette

**Identité matérielle contrôlée :** Oracc `textid=P363353` ; eBL `museumNumber=IM.65056`, `externalNumbers.cdliNumber=P363353`, fouille W 20030/7 ; catalogue Oracc W 20030/007. Désignation bibliographique Oracc : **BagM Beih. 02, 089** ; *subgenre* : **List of apkallu**, avec la précision « list of apkallu and ummanu ». Provenance : Uruk, sanctuaire du Rēš, secteur Le XVI/3.

Le [ZIP direct Oracc CAMS/GKAB](https://oracc.museum.upenn.edu/json/cams-gkab.zip) a été téléchargé : **29 344 134 octets**, **585 fichiers corpusjson**. Lecture de `cams/gkab/corpusjson/P363353.json` par son arbre `cdl` et ses jalons `line-start`, puis de l’entrée P363353 dans `cams/gkab/catalogue.json`. L’archive porte un horodatage de génération d’août 2024 ; celui-ci ne date ni la tablette ni toutes les révisions savantes. Le serveur a exigé un téléchargement sans validation du certificat TLS ; l’identité et la date ont été recoupées avec eBL.

L’[API eBL IM.65056](https://www.ebl.lmu.de/api/fragments/IM.65056), **370 813 octets**, contient **74 éléments dans `text.lines`**, mais **25 lignes inscrites : 16 au recto et 9 au verso**. Les autres éléments sont traductions, notes ou indications de mise en page. Les lire comme 74 lignes antiques fausserait les renvois. La présente concordance emploie `o` = recto et `r` = verso.

**Oracc et eBL ne sont pas deux témoins indépendants.** eBL signale en revanche un véritable autre témoin, **MLC 2203**, parallèle à **o 8–12**, utilisé pour certaines restitutions. Cette information est lue dans l’introduction et les notes d’IM 65056 ; MLC 2203 n’a pas été collationné séparément ici et ne fournit pas un second exemplaire de la ligne d’Uʾana, o 1.

### 2.2. Adapa : composition, version et témoin ne sont pas synonymes

Lecture de la [notice eBL L 1.7](https://www.ebl.lmu.de/api/texts/L/1/7), des **78 lignes annotées MB** du [chapitre médio-babylonien](https://www.ebl.lmu.de/api/texts/L/1/7/chapters/MB/-) et des **97 unités numérotées** du [chapitre babylonien standard SB](https://www.ebl.lmu.de/api/texts/L/1/7/chapters/SB/-). Ces décomptes numériques ne mesurent pas le nombre de vers intégralement conservés ni celui d’une version originelle.

- **MB : VAT 348 = EA 356 = CDLI P270855**, Tell el-Amarna, XIVe siècle av. n. è. Un seul manuscrit est déclaré pour ce chapitre. Les numéros **1′–78′ sont ceux de l’édition eBL**, pas la simple succession des lignes physiques. Par exemple MB 11′ correspond au recto 10′b–12′a ; MB 57′ au verso 13c–15a ; MB 77′ au verso 34.
- **SB :** MLC 1296, K 15072, K 8743, K 8214, K 9994 et Rm 618 figurent dans les métadonnées ; **DT 227** est donné comme fragment d’attribution incertaine. Il ne faut pas compter ces notices comme autant de récits complets. Les passages a+ sont principalement documentés par **MLC 1296**, avec K 15072 pour une partie ; les passages e+ retenus ici le sont par **K 8214**. Rm 618 est un document de catalogue évoqué par l’introduction, non une copie continue de l’aventure.
- Les témoins SB sont classés néo-assyriens dans eBL. Les fragments de Ninive appartiennent au contexte des bibliothèques du VIIe siècle av. n. è., sans imposer ce siècle comme date exacte de gravure de chaque fragment. **La provenance de MLC 1296 est incertaine.**

La notice eBL rappelle les versions sumériennes plus anciennes, notamment de Meturan et Nippur. Elles établissent l’ancienneté de la tradition, mais ne sont pas fondues ici dans le texte d’Amarna. La synthèse moderne de l’introduction, qui présente Adapa comme premier sage antédiluvien civilisateur, n’est pas traitée comme une ligne du récit.

### 2.3. Recherche CDLI : contrôle des identifiants, pas décompte automatique des témoins

L’[export CSV demandé](https://cdli.earth/search?simple-value%5B%5D=Adapa&simple-field%5B%5D=keyword&format=csv) a bien renvoyé **9 résultats et 58 colonnes**. Les identifiants numériques `artifact_id` ci-dessous sont rendus avec leur préfixe usuel P.

| CDLI | Désignation / objet | Provenance ; période de la notice | Usage dans cette concordance |
|---|---|---|---|
| P270855 | VAT 00348 ; EA 356 | Amarna ; médio-babylonien, ca 1400–1100 | Témoin principal MB ; identification recoupée avec eBL. |
| P397540 | K 8214 ; PSBA 16, 274–275 | Ninive ; néo-assyrien, ca 911–612 | Témoin SB du groupe e+. |
| P401152 | K 15072 ; OrNS 43, 162–164 | Ninive ; néo-assyrien | Fragment SB, notamment groupe a+. |
| P278678 | N 3662 | Nippur ; médio-babylonien | Fragment sumérien ; notice repérée, texte non édité ici. |
| P355730 | Haddad 158 ; ex. 002 | Meturan ; paléo-babylonien, ca 1900–1600 | Témoin sumérien ; notice seule pour ce travail. |
| P343313 | Ist Ni 4436 ; ex. 001 | Nippur ; paléo-babylonien | Témoin sumérien ; notice seule. |
| P508604 | Haddad 140 + 142 ; ex. 003 | Meturan ; paléo-babylonien | Témoins joints, non deux entrées indépendantes ici. |
| P480325 | CDLI Literary 002295 / Q002295, composite | Provenance non renseignée ; paléo-babylonien | **Texte composite, pas tablette indépendante.** |
| P238268 | K 3304 + K 8785 + K 9217 ; CT 30, pl. 11 | Ninive ; néo-assyrien ; divination | Résultat de recherche **non retenu comme témoin du récit** : la notice renvoie à un texte rituel/médical d’extispicine. |

Les plages de période CDLI sont des catégories de catalogue, non les dates précises de chaque copie. L’export n’est ni exhaustif du dossier Adapa, ni homogène : il comprend des témoins, un composite et un résultat non pertinent pour le récit.

## 3. Tableau des noms, rôles, relations et strates chronologiques

| Nom / forme | Passage vérifiable | Rôle et relation effectivement formulés | Date du témoin ou du transmetteur | Époque racontée |
|---|---|---|---|---|
| **Adapa**, *adapa mār ea* | MB 11′ ; 57′ ; 76′ | « Fils d’Ea » ; pêcheur pour le temple de son maître ; Ea est « mon seigneur ». | VAT 348, XIVe s. av. n. è. | Passé mythique ; ni roi contemporain ni Déluge nommés dans ces passages. |
| **Adapa**, *apkallu mār eridu* | SB a+5–7 ; nom en a+16 | Sage d’Eridu, créé par Ea parmi les humains ; sagesse sans vie éternelle, a+4. | MLC 1296, néo-assyrien ; provenance incertaine. | Passé mythique d’Eridu. |
| **Uʾana / U’an / Uanna**, signes U₄–d60 | Uruk o 1 | *Apkallu* au temps du roi **Ayalu** ; synchronisme, non filiation ni récit d’enseignement. | IM 65056, **16 mai 165 av. n. è.** | Première place de la série des sept sages, comprise comme antédiluvienne. |
| **Uʾana-Adap[a]**, u₄-an-na-a-da-p[a₃] | Catalogue assyrien, l. 6 = K 2248 o 6–7 | Désignation composée d’un récepteur/proclamateur de savoirs ; association nominale antique. | K 2248, Ninive, néo-assyrien, contexte du VIIe s. av. n. è. | Autorité des origines, sans synchronisme royal dans cette rubrique. |
| **[Ad]apa** sous dictée | Catalogue d+22 = K 9717 r 19 | Écrit à la dictée d’un personnage non identifiable dans la lacune. | K 9717, Ninive, néo-assyrien. | Tradition d’« avant le Déluge » évoquée dans l’incipit précédent, d+21. |
| **Ὠάννης**, accusatif **Ὠάννην**, génitif **Ὠάννου** | Bérose fr. 1 §3 ; fr. 6, FHG II | Être marin enseignant les arts ; les suivants développent son enseignement. **Ea et Adapa ne sont pas nommés.** | Bérose : début IIIe s. av. n. è. ; extrait grec chez Syncelle, vers 800–810 de n. è. ; codex non collationné. | Première année des origines ; série antédiluvienne. |
| **Ἀννήδωτος**, Annédôtos | Bérose fr. 6 ; Abydène fr. 1 | Désignation transmise avec des emplois et décomptes divergents ; chez Abydène, un deuxième être est **semblable** à Oannès. | Branches impériales/tardives transmises par Syncelle. | Règnes antédiluviens, placement variant selon la branche. |

**Ne pas confondre graphie et équivalence :** Uanna, U’an et Uʾana sont ici des lectures/normalisations du même premier nom de la tablette, non trois attestations indépendantes. Inversement **Uʾaneduga**, deuxième sage, n’est pas une simple graphie d’Uʾana. La forme grecque écrite dans une traduction anglaise d’eBL (« Oannes-Adapa ») n’est pas un mot grec gravé sur K 2248.

## 4. Adapa : concordance par séquence

Source : eBL L 1.7 ; **MB** = chapitre d’Amarna, numéros avec prime ; **SB** = version standard, groupes a+, e+. Les renvois physiques détaillés, conservés séparément des numéros d’édition, sont dans le CSV. Pour SB, le chiffre placé avant les coordonnées physiques est le numéro de manuscrit dans le chapitre : 1 = MLC 1296 ; 2 = K 15072 ; 4 = K 8214.

| ID | Passage et noms | Contenu et relations explicites | Réserve |
|---|---|---|---|
| A01 | **Ea; Adapa (nom en a+16)** — a+3–a+7 | Le récit distingue explicitement sagesse et immortalité. Le sage est humain; aucune morphologie de poisson n’est décrite. Ea → sagesse accordée au protagoniste; vie éternelle non accordée | Le nom Adapa n’est pas écrit dans a+3–7; identification par la suite, a+16. Lecture de šeddi en a+6 discutée. |
| A02 | **Adapa; Eridu** — a+9–a+16 | Le personnage prépare la table et conduit une embarcation pour la pêche; son nom est explicitement donné en a+16. Adapa → préparation du pain, de l’eau et du poisson pour le culte d’Eridu | Ne dit pas qu’il enseigna l’agriculture, les lois ou l’écriture à toute l’humanité. |
| A03 | **Adapa; Ea** — a+17–a+22 | Le bateau avance sans aviron de gouverne et Adapa le dirige sans perche, selon la traduction eBL. Adapa → navigation; Ea au repos | Le début de a+17 est discuté; le passage ne dit pas qu’Adapa ignore le maniement du bateau. |
| A04 | **Adapa; Ea; Anu; Ilabrat; Vent du Sud** — 4'–14' | La malédiction brise l’aile du Vent du Sud; le vent ne souffle plus pendant sept jours; Anu convoque Adapa. Adapa appelé fils d’Ea en 11′; Anu interroge Ilabrat | mār Ea est une relation explicitement formulée; sa portée mythologique n’impose pas une généalogie biologique. Aucune mention de Pazuzu. |
| A05 | **Ea; Adapa; Anu; Dumuzi; Gizzida** — 15'–32' | Ea prépare Adapa, le fait revêtir de deuil et lui prescrit la réponse à donner aux deux dieux de la porte. Ea → instructions; Dumuzi et Gizzida → intercession annoncée | Plusieurs débuts de lignes restaurés, notamment 18′–21′; traduction de 15′ discutée dans eBL. |
| A06 | **Ea; Adapa** — 33'–38' | Ea annonce des aliments et une eau de mort, puis insiste sur le respect de ses paroles. Ea → interdiction de manger et boire; autorisation du vêtement et de l’huile | La note eBL indique aussi une traduction conditionnelle possible: si l’on t’offre…; l’intention trompeuse n’est donc pas univoque. |
| A07 | **Adapa; Anu; Dumuzi; Gizzida** — 39'–52' | Adapa monte, rencontre les dieux et reproduit la réponse prescrite sur leur disparition du pays. Messager d’Anu → ascension; les deux dieux → échange et rire | Uanna et Oannès ne sont pas nommés. |
| A08 | **Adapa; Anu; Dumuzi; Gizzida; Vent du Sud** — 53'–64' | Adapa explique qu’il pêchait, que le Vent du Sud l’a fait chavirer et qu’il l’a maudit dans sa colère. Adapa → pêche pour son maître; Dumuzi et Gizzida → parole favorable auprès d’Anu | La mer est une scène de pêche; aucune sortie civilisatrice hors de la mer. Sens de 58′ et 60′ discuté. |
| A09 | **Ea; Anu; Adapa (référent)** — 65'–67' | Anu s’étonne de ce qu’Ea a déjà révélé à l’humain et de l’assurance qu’il lui a donnée. Ea → divulgation concernant ciel et terre à un humain | Analyse de lā banīta et construction de la phrase discutées. Le savoir n’est pas présenté ici comme acquis seulement pendant l’ascension. |
| A10 | **Adapa; Anu; Ea** — 68'–78' | Adapa accepte huile et vêtement mais refuse de manger et boire; il invoque Ea; ordre est donné de le ramener sur sa terre. Anu → offre; Adapa → refus; Ea nommé comme maître et auteur de l’interdiction | 75′ endommagée; 77′ partiellement restituée; 78′ lacunaire. Pas de scène finale d’enseignement universel. |
| A11 | **Anu; Ea; Adapa** — e+4–e+12 | La fin standard conserve une contemplation céleste et des dispositions divines concernant Adapa. Anu rit des actes d’Ea; Adapa contemple le ciel | Texte lacunaire: ne pas en tirer un récit complet d’investiture ou combler les pertes à partir de Talon. |
| A12 | **Adapa (contexte); Vent du Sud; Ninkarrak** — e+13–e+20 | La fin rapproche le récit du vent et du soin des affections humaines. Vent du Sud → atteinte corporelle; Ninkarrak → soulagement dans la traduction restituée | Nombreux débuts de lignes restaurés; raccord narratif et rituel à distinguer d’une liste des arts inventés. |

**Deux ancrages particulièrement nets :**

> *ana šuātu nēmeqa iddiššu napišta dārīta ul iddiššu* — SB a+4, MLC 1296 o i 4′.
>
> « À lui il accorda la sagesse ; la vie éternelle, il ne la lui accorda pas. » Traduction de travail de la ligne éditée.

> *adapa mār ea* — MB 11′, VAT 348 o 10′b–12′a.
>
> « Adapa, fils d’Ea. » Le syntagme est bien dans le récit, contrairement aux noms Uanna et Oannès.

## 5. Uruk : les sept premiers noms et les articulations de la liste

Source : P363353 / IM 65056. Les graphies courantes chez Talon sont rapprochées des formes eBL, sans effacer les variantes Oracc. Les crochets des débuts de ligne ne doivent pas être supprimés dans une citation philologique.

| ID | Passage et noms | Contenu et relations explicites | Réserve |
|---|---|---|---|
| U01 | **Uʾana / U’an / Uanna** — o 1 | [Au temps] du roi Ayalu, Uʾana / U’an / Uanna était le sage. Ayalu roi ↔ Uʾana / U’an / Uanna apkallu; synchronisme, non filiation | Uanna et U’an sont des normalisations/lectures; pas trois personnes distinctes. Aucun nom Adapa ni équation grecque dans la ligne. |
| U02 | **Uʾaneduga / U’anduga** — o 2 | [Au temps] du roi Alalĝar, Uʾaneduga / U’anduga était le sage. Alalĝar roi ↔ Uʾaneduga / U’anduga apkallu; synchronisme, non filiation | Le second nom n’est pas une variante du premier sage; Oracc lit dug₃-ga dans sa translittération. Aucun nom Adapa ni équation grecque dans la ligne. |
| U03 | **Enmeduga** — o 3 | [Au temps] du roi Ameluʾana, Enmeduga était le sage. Ameluʾana roi ↔ Enmeduga apkallu; synchronisme, non filiation | Aucun autre rôle individuel dans cette ligne. Aucun nom Adapa ni équation grecque dans la ligne. |
| U04 | **Enmegalama / Enmegalamma** — o 4 | [Au temps] du roi Amegalʾana, Enmegalama / Enmegalamma était le sage. Amegalʾana roi ↔ Enmegalama / Enmegalamma apkallu; synchronisme, non filiation | Variantes de normalisation; ne pas en déduire une variante narrative. Aucun nom Adapa ni équation grecque dans la ligne. |
| U05 | **Enmebuluĝa / Enmebulugga** — o 5 | [Au temps] du roi Enmeʾušumgalʾana, Enmebuluĝa / Enmebulugga était le sage. Enmeʾušumgalʾana roi ↔ Enmebuluĝa / Enmebulugga apkallu; synchronisme, non filiation | Aucun autre rôle individuel dans cette ligne. Aucun nom Adapa ni équation grecque dans la ligne. |
| U06 | **Anʾenlilda / Anenlilda** — o 6 | [Au temps] du roi Dumuzi le berger, Anʾenlilda / Anenlilda était le sage. Dumuzi le berger roi ↔ Anʾenlilda / Anenlilda apkallu; synchronisme, non filiation | Dumuzi est ici un roi de la liste; ne pas assimiler cette relation à la scène de la porte céleste d’Adapa. Aucun nom Adapa ni équation grecque dans la ligne. |
| U07 | **Uduʾabzu / Utu’abzu** — o 7 | [Au temps] du roi Enmedurʾanki, Uduʾabzu / Utu’abzu était le sage. Enmedurʾanki roi ↔ Uduʾabzu / Utu’abzu apkallu; synchronisme, non filiation | eBL lit u₃-du₂-abzu, Oracc u₃-tu-abzu; aucune ascension au ciel n’est énoncée dans cette ligne d’Uruk. Aucun nom Adapa ni équation grecque dans la ligne. |
| U08 | **Enmerkar; Nungalpiriĝgal; Inana; Ninʾagal; Anu** — o 8–11 | Un huitième apkallu est placé après les sept premiers; eBL comprend BALAG comme tambour, non comme lyre. Enmerkar ↔ Nungalpiriĝgal; descente d’Inana à l’Eanna; fabrication/installation d’un instrument devant Anu | Après le Déluge n’est pas intégralement conservé; eBL utilise le parallèle MLC 2203 pour o 8–12, témoin distinct mais ne conservant pas o 1. |
| U09 | **Gilgāmeš; Sîn-lēqi-unnīni** — o 12 | La liste change de titre pour la série des savants. Gilgāmeš roi ↔ Sîn-lēqi-unnīni savant | Ce changement intervient après o 8–11, et non immédiatement après le septième apkallu. |
| U10 | **Assarhaddon; Aba-ninnu-dari; Aḥiqar** — r 3–5 | Le verbe appeler donne un vrai exemple d’équivalence nominale antique dans la liste. Le savant r 3 est celui que les Araméens appellent Aḥiqar en r 4 | La lecture ancienne Aba-Enlil-dari est remplacée par Aba-ninnu-dari dans eBL. r 5 et Niqaquru restent discutés; ne pas imposer un second alias. |
| U11 | **Anu-bēlšunu; Nidintu-Anu; Sîn-lēqi-unnīni; Anu; Antu** — r 6–7 | Le colophon formule une filiation savante et affirme la copie de sa main. Anu-bēlšunu fils de Nidintu-Anu, descendant de Sîn-lēqi-unnīni | La revendication de descendance ne prouve pas la continuité biologique depuis l’auteur héroïque. |
| U12 | **Antiochos; Anu** — r 8–9 | Date antique conservée; conversion au 16 mai 165 donnée par Oracc et eBL. Antiochos roi; défense d’emporter la tablette pour celui qui révère Anu | Antiochos IV est l’identification du catalogue Oracc, non une épithète écrite dans le colophon. |

Le premier nom est rendu chez eBL par **Uʾana**, là où Talon écrit **U’an**. La formule peut être paraphrasée : « [Au temps] du roi Ayalu, Uʾana était le sage. » **Elle ne dit pas** : « Adapa était appelé Uanna » ; « Uanna était un poisson » ; « Uanna sortit de la mer » ; « il enseigna l’écriture ». Aucun de ces prédicats n’est contenu dans o 1.

Le contenu lexical de certains noms ne remplace pas un récit : le nom du septième sage, lu **Uduʾabzu** par eBL, **Utu’abzu** dans la tradition suivie par Talon, n’énonce pas à lui seul une ascension céleste dans cette tablette. Il faudrait citer un autre texte pour cette action.

## 6. Le raccord cunéiforme Uʾana–Adapa : ce qui est attesté, ce qui reste restitué

Un contrôle complémentaire ciblé a été nécessaire pour ne pas réduire le rapprochement à une hypothèse moderne : le [Catalogue assyrien des textes et auteurs, eBL L 0.0 NA](https://www.ebl.lmu.de/api/texts/L/0/0/chapters/NA/-), selon l’édition numérique renvoyant à Tonio Mitto, 2022, *Kaskal* 19, p. 109–136, [DOI 10.1400/291716](https://doi.org/10.1400/291716). Le texte imprimé de cet article n’a pas été dépouillé séparément ; les pages ci-dessous sont les renvois donnés dans les notes de l’édition eBL effectivement lue.

| ID | Passage et noms | Contenu et relations explicites | Réserve |
|---|---|---|---|
| C01 | **Uʾana-Adap[a]** — 6 | [Ce sont les choses qui furent révélées à] Uʾana-Adap[a] et [qu’]il proclama: paraphrase prudente de la rubrique eBL. Nom composé associant Uʾana et Adapa dans une même désignation | Ce n’est pas une phrase bilingue Uanna = Oannès; le grec Oannes-Adapa de la traduction anglaise est un choix éditorial moderne. |
| C02 | **[Ad]apa** — d+21–d+22 | La nouvelle édition n’insère pas Uʾana dans la lacune de d+21. Adapa écrit à la dictée d’un personnage dont le nom manque | Ne pas faire de cette lacune une preuve d’une dictée d’Uanna à Adapa; la séparation entre rubriques est aussi importante. |

### C01 : portée exacte de la preuve

K 2248 o 6 conserve la séquence **`{m}u₄-an-na-a-da-p[a₃]`**. L’édition eBL normalise **uʾana-adap[a]**. Le cadre est rendu par : **`[annûtu ša] uʾana-adap[a] [ušabrīšū-m]a? idbub[u]`** (l. 6 d’édition, lignes physiques 6–7).

- L’union des éléments **Uʾana–Adapa** est une donnée ancienne, avec le dernier signe du nom restitué.
- Le verbe de révélation est largement restitué ; l’attribution d’une proclamation s’appuie sur **idbub[u]**. Il faut conserver cette différence de solidité.
- Le passage autorise à parler d’une **association ou identification savante antique** ; il ne démontre ni que les deux personnages eurent toujours la même origine narrative, ni que le récit d’Amarna donnait au pêcheur un corps de poisson.

### C02 : une restitution à ne pas réintroduire subrepticement

Pour d+21–22, la note eBL explique expressément que **Uʾana n’est pas inséré dans la lacune** précédant la mention d’Adapa : le dictant pourrait être un autre personnage. La proposition « Uanna dicta à Adapa » serait donc, ici, **une restitution hypothétique**, non une relation conservée. Cette réserve ne supprime pas C01 ; elle empêche seulement d’ajouter une preuve artificielle.

## 7. Oannès : la chaîne grecque réellement accessible

### 7.1. De la référence du dossier au texte lu

Le dossier initial renvoie à **Burstein 1978**, par Talon et Dalley, et à l’article **Burstein 1989, “Berossus”, Iranica**, p. 165–166. Le livre de 1978 **n’a pas été directement consulté dans ce travail** ; ses p. 13–14 ne sont donc pas invoquées comme vérifiées. L’[article Iranica](https://www.iranicaonline.org/articles/berossus-babylonian-4th-3rd-century-priest-chronicler-whose-work-has-some-bearing-on-iranian-history/), relu, établit le caractère indirect de la conservation et renvoie à Jacoby et Schnabel.

Pour lire effectivement le grec, le contrôle a porté sur le **Digital Fragmenta Historicorum Graecorum (DFHG)**, transcription numérique de l’édition de **Karl Müller**, non sur l’édition Jacoby non consultée :

- [**Berosus Chaldaeus**, FHG II (1848)](https://www.dfhg-project.org/DFHG/digger.php?what%5B%5D=author%7CBEROSUS+CHALDAEUS&onoffswitch=on) : **fr. 1 §3**, p. **496–497**, extrait attribué à Alexandre Polyhistor chez Syncelle ; **fr. 6**, p. **500**, branche attribuée à Apollodore.
- [**Abydenus**, FHG IV (1851)](https://www.dfhg-project.org/DFHG/digger.php?what%5B%5D=author%7CABYDENUS&onoffswitch=on) : **fr. 1**, p. **280**, grec de Syncelle ; fr. 2, p. 281, parallèle arménien représenté par une traduction latine.
- [Eulogikon, texte grec des fragments](https://eulogikon.org/works/berossus-babylonian-history-fragments-iny-aa), lecture de contrôle : texte nettoyé, sans le même appareil ni toute la segmentation de FHG. **Ce n’est pas un nouveau témoin antique.** Les citations de référence restent celles de DFHG/FHG.
- [Eusèbe, *Chronique* I, traduction anglaise Attalus](https://www.attalus.org/translate/eusebius4.html) : pages **9**, **13**, **31**, selon Schoene–Petermann. Le site avertit que sa traduction passe par le latin de l’arménien et tient compte du grec lorsqu’il est disponible ; ce n’est **ni du grec conservé d’Eusèbe, ni une traduction littérale autonome de l’arménien**.

**Les numéros de fragments de ce rapport sont ceux de Müller/FHG, pas ceux de Jacoby ni de Burstein.** Les pages 28 B–30 A, 38 B et 39 B de Syncelle sont les anciens repères cités dans FHG ; elles ne doivent pas être appliquées sans conversion à une édition moderne. Pour une vérification immédiate, utiliser d’abord auteur + fragment + paragraphe dans DFHG.

### 7.2. Schéma de transmission et degré de contrôle

**Bérose, *Babyloniaca*, début IIIe s. av. n. è. — original grec perdu**

→ **Alexandre Polyhistor**, Ier s. av. n. è., abrègement perdu : nommé dans l’intitulé et la clôture de l’extrait du fr. 1.

→ **Eusèbe**, début IVe s. de n. è., *Chronique* : relais connu par le parallèle arménien et par la tradition chronographique ; son original grec n’est pas intégralement conservé.

→ **Georges le Syncelle**, vers 800–810 de n. è. : grec effectivement accessible dans l’extrait édité. L’intitulé annonce « tiré d’Alexandre Polyhistor » ; la clôture précise que Polyhistor rapporte ce que Bérose dit au livre I. **Ces balises établissent une attribution d’extrait, pas la fidélité verbatim à l’autographe de Bérose.**

Branches à conserver séparées :

- **Apollodore → transmission chronographique → Syncelle**, fr. 6 : Syncelle compare explicitement son placement des apparitions à ceux d’Alexandre et d’Abydène.
- **Abydène**, datation incertaine, généralement placé à l’époque impériale, reprend la tradition bérossienne ; il est conservé par **Eusèbe/sa branche arménienne** et par **Syncelle**. Son second Annédôtos n’est pas situé exactement comme dans l’autre branche.

Le détail de tous les intermédiaires — notamment la place éventuelle d’Africanus — n’est pas établi ici par collation des manuscrits. La préface ancienne de Müller propose elle-même des articulations en partie conjecturales. **Ne pas transformer un schéma de transmission savant en suite de copies matériellement conservées.** Aucune date de codex de Syncelle n’a été vérifiée : vers 810 date sa rédaction, non le manuscrit médiéval utilisé par l’éditeur.

### 7.3. Concordance des passages grecs

| ID | Passage et noms | Contenu et relations explicites | Réserve |
|---|---|---|---|
| G01 | **Oannès; Apollodore** — fr. 1 §3; FHG II, p. 496–497; Syncelle p. 28 B–30 A (ensemble du fr. 1) | Apparition la première année; corps de poisson, tête humaine sous la tête du poisson, pieds humains sortant de la queue. Oannès → mer voisine de la Babylonie; Apollodore cité comme garant | Ni Adapa ni Ea ne sont nommés; la mer Érythrée antique n’est pas simplement la mer Rouge moderne. |
| G02 | **Oannès; humains** — fr. 1 §3; FHG II, p. 496–497 | Écriture, savoirs, arts, fondation des villes et temples, lois, géométrie, semailles et récoltes. Oannès → transmission aux humains | Programme beaucoup plus large que les tâches cultuelles du récit d’Adapa; ce n’est pas une citation du cunéiforme. |
| G03 | **Oannès** — fr. 1 §3; FHG II, p. 496–497 | Il ne prend pas de nourriture durant son séjour diurne parmi les hommes; il passe la nuit en mer. Oannès → séjour diurne parmi les hommes; retour nocturne à la mer | Ne décrit pas un refus de nourriture de vie offerte par Anu; comparaison thématique seulement. |
| G04 | **Oannès; êtres ultérieurs** — fr. 1 §3–6; FHG II, p. 496–497 | Le discours transmis introduit ensuite la cosmogonie; l’apparition d’autres êtres est annoncée pour la liste des rois. Oannès → écrit transmis aux humains; d’autres êtres semblables doivent apparaître | Oannès n’est pas identifié à Bēlos; récit enchâssé, non création du monde accomplie par Oannès. |
| G05 | **Oannès / Annédôtos; Ammenôn; Odakôn; Euedôrachos** — fr. 6; FHG II, p. 500; Syncelle p. 39 B | La branche attribuée à Apollodore transmet une chronologie et des désignations qui ne s’alignent pas simplement sur le fr. 1. Apparition sous Ammenôn; Odakôn sous Euedôrachos; tous détaillent ce qu’Oannès avait exposé sommairement | FHG donne deuxième? comme conjecture pour μυσαρόν: ne pas transformer une conjecture en nom antique assuré. Les comparaisons chronologiques entre auteurs sont des interventions du transmetteur. |
| G06 | **Oannès; deuxième Annédôtos; Amillaros** — Abydène fr. 1; FHG IV, p. 280; Syncelle p. 38 B | La relation formulée est une similitude entre deux êtres, et non une identité de personne. Deuxième Annédôtos → semblable d’aspect à Oannès, sous Amillaros | Branche dérivée de la même tradition bérossienne, non attestation mésopotamienne indépendante; date d’Abydène incertaine, généralement impériale. |
| G07 | **Euedôkos; Eneugamos; Eneuboulos; Anêmentos; Anôdaphos** — Abydène fr. 1; FHG IV, p. 280; Syncelle p. 38 B | La branche d’Abydène donne des noms absents de la liste brève du fr. 6 de Bérose. Quatre êtres → mer vers terre sous Daôs; Anôdaphos → règne d’Euedôreschos | Ne pas fusionner ces formes en une unique liste grecque restituée ni imposer une correspondance nominale un à un avec les sept sages d’Uruk. |

### 7.4. Trois extraits-repères et leur portée

**Apparition et nom — fr. 1 §3 :**

> **ὀνόματι Ὠάννην** ; **ἐκ τῆς Ἐρυθρᾶς θαλάσσης**
>
> « nommé Oannès » ; « depuis la mer Érythrée ». Traduction de travail des syntagmes transmis.

Le texte précise une région maritime **limitrophe de la Babylonie**. C’est ce contexte qui oriente vers le Golfe ; la traduction moderne « mer Rouge » ne doit pas imposer la géographie actuelle. La description juxtapose corps de poisson, tête humaine sous sa tête et pieds humains : **elle n’affirme pas qu’un prêtre historique portait réellement une dépouille de poisson**.

**Transmission des savoirs — fr. 1 §3 :**

> **παραδιδόναι τε τοῖς ἀνθρώποις γραμμάτων καὶ μαθημάτων καὶ τεχνῶν παντοδαπῶν ἐμπειρίαν**
>
> « transmettre aux humains la connaissance de l’écriture, des savoirs et des arts de toutes sortes ». Traduction de travail.

Le programme est explicitement universalisant ; le passage ajoute villes, temples, lois, géométrie, semailles et récoltes. Il ne correspond pas à une traduction mot à mot d’Uruk o 1, qui ne contient que le couplage roi–sage.

**Deuxième être distinct — Abydène fr. 1 :**

> **παραπλήσιον Ὠάννῃ τὴν ἰδέαν ἡμιδαίμονα**
>
> « un demi-démon semblable d’aspect à Oannès ». Traduction de travail ; *hēmidaimōn* désigne ici une catégorie d’être surnaturel, pas nécessairement un démon malfaisant au sens chrétien.

Cette formulation donne une **relation de ressemblance**, non l’alias d’une seule personne. De même, sous le roi Daôs, les quatre noms d’Abydène ne doivent pas être redistribués arbitrairement sur les sept noms cunéiformes. Le grec **Ἀννήδωτον τέταρτον** de la branche d’Apollodore et les **quatre êtres** de l’autre branche ne sont pas à harmoniser silencieusement.

## 8. Concordance transversale : équivalences, rapprochements, différences

| Proposition comparée | Passages | Verdict et justification |
|---|---|---|
| **Uanna = U’an = Uʾana** pour le premier nom d’Uruk | U01 | Même entrée et même écriture de base ; diversité de lectures/normalisations modernes, pas trois figures. |
| **Uʾana et Adapa ont été associés dans l’Antiquité** | C01 | **Oui : nom composé Uʾana-Adap[a].** Association savante attestée, avec le dernier signe restauré. Ne pas la présenter comme une découverte moderne seulement. |
| **Uʾana dicta personnellement son savoir à Adapa** | C02 | **Non établi dans le passage contrôlé** : le nom du dictant manque ; l’édition actuelle ne restitue pas Uʾana. |
| **Uanna/U’an ↔ Oannès** | U01 ; G01–G04 ; C01 ; entrée CSV R01 | **Identification comparatiste forte** : proximité du nom, place inaugurale et fonction savante ; aucune équation bilingue conservée dans ces passages. Le nom composé renforce le raccord des dossiers, pas une identité universelle des récits. |
| **Adapa et Oannès reçoivent/transmettent un savoir exceptionnel** | A01, A09 ; C01 ; G02, G04 | Thème commun, mais échelles et destinataires différents : dons d’Ea et pratique cultuelle chez Adapa ; programme de civilisation humaine chez Oannès. |
| **Adapa et Oannès sont tous deux des êtres-poissons** | A02–A03, A08 ; G01 | **Non pour le récit d’Adapa lu ici** : un pêcheur et navigateur n’est pas un hybride pisciforme. La morphologie est explicite seulement dans la branche grecque étudiée. |
| **Le refus de nourriture est le même épisode** | A06, A10 ; G03 | **Non** : refus motivé d’une offre céleste contre absence de prise de nourriture pendant le séjour diurne chez les humains. Analogie de motif, non identité narrative. |
| **La mer = l’apsû d’Ea** | A08 ; G01, G03 ; U07 | **Non démontré** : la mer de la pêche, la mer du récit grec et l’abzu dans un nom propre ne sont pas des indications géographiques interchangeables. |
| **Les sept sages d’Uruk sont sept apparitions grecques exactement concordantes** | U01–U08 ; G05–G07 | **Non établi** : listes, répartitions sous les rois et formes des noms diffèrent ; les branches grecques divergent entre elles. |
| **Le retour d’Adapa fonde expressément toutes les disciplines savantes** | A10–A12 ; G02 | **Pas dans ces lignes** : retour ordonné et horizon thérapeutique fragmentaire, mais pas de scène conservée où Adapa enseigne l’ensemble des arts à l’humanité. |

## 9. Ce que la vérification change à la lecture de Talon

Le PDF fourni a été relu intégralement. **Pagination de l’article imprimé → page du PDF** : p. 26 → PDF 3 ; p. 27 → PDF 4 ; p. 30 → PDF 7 ; p. 31 → PDF 8. Le texte principal occupe p. 25–33 ; la bibliographie du fac-similé continue p. 34–36. Le PDF porte 2003, tandis que le dossier signale une notice éditoriale actuelle datée 2004 ; cette divergence bibliographique ne change aucune date de témoin antique.

| Talon, passage précis | Contrôle primaire | Traitement conseillé |
|---|---|---|
| **p. 26 / PDF 3** : « Ce personnage nous a été décrit en grec par Bérose », après la mention d’Adapa | U01 ; C01 ; G01 | Remplacer le raccourci par trois étapes : Adapa narratif ; association cunéiforme Uʾana-Adapa ; Oannès grec rapproché d’Uʾana. Talon condense ce dossier, mais Bérose transmis ne nomme pas Adapa dans le passage lu. |
| **p. 26–27 / PDF 3–4** : Adapa ignore le maniement du bateau, qui dérive | SB a+15 et a+20–21 | L’édition eBL décrit un navigateur dirigeant le bateau, même sans ses instruments habituels ; l’incompétence est une interprétation secondaire, non le constat textuel retenu ici. |
| **p. 27 / PDF 4** : le Vent du Sud serait « le célèbre Pazuzu » | MB 4′–14′ ; 55′–61′ | Conserver Vent du Sud comme désignation du récit ; **Pazuzu n’est pas nommé** dans ces lignes. Une identification externe exige une démonstration distincte. |
| **p. 27 / PDF 4** : Adapa aurait acquis aux cieux un savoir qu’il fallait empêcher de rapporter sur terre | SB a+3–4 ; MB 65′–67′ ; SB e+7–12 | Le savoir est déjà accordé au début et attribué à Ea lors de l’audience. La contemplation du ciel existe dans la fin SB lacunaire, mais ne prouve pas toute la motivation prêtée à Anu par Talon. |
| **p. 27–28 / PDF 4–5** : ruse d’Ea et mise en place d’une longue tradition de prêtres et savants | MB 33′–38′ et 68′–78′ ; SB e+13–20 | Distinguer les gestes racontés de leur interprétation étiologique. Le texte conserve une tension sagesse/vie et un horizon rituel ; il ne raconte pas intégralement l’institution de toutes les disciplines. |
| **p. 30–31 / PDF 7–8** : liste d’Uruk et colophon | U01–U12 | La datation et le premier sage sont confirmés. Garder les restitutions, le huitième apkallu après les sept et le changement de titre à o 12. Ne pas reprendre sans contrôle les lectures vieillies d’autres entrées. |

Deux exemples concrets de progrès éditorial évitent de figer la traduction de Talon : **o 15**, eBL lit désormais **Nazi-maruttaš**, non Abi-Ešuḫ, et **Gimil-Gula**, là où les éditions antérieures lisaient Šū-Gula ; **r 3**, eBL lit **Aba-ninnu-dari**, non Aba-Enlil-dari. Pour **o 9–11**, eBL discute un **tambour *balaĝ/lilissu*** plutôt que la lyre traduite par Talon. Ces changements sont des différences de lecture/interprétation d’une même tablette, pas de nouveaux témoins.

## 10. Références vérifiables et limites

### Sources de départ

- `co-scientist-outputs/hommes-poissons-mesopotamie-dossier.md`, état du 22 novembre 2026 : point de départ et distinctions initiales, **non témoin antique**.
- Philippe Talon, « La transmission du savoir en Mésopotamie ancienne », *Civilisations* 52-1, p. 25–33, PDF fourni `uploads/La transmission du savoir en M_sopotamie ancienne (681054).pdf` ; [texte et notice OpenEdition](https://journals.openedition.org/civilisations/734). Références précises utilisées : p. 26–28, 30–31 ; bibliographie p. 34–36 du fac-similé.

### Éditions cunéiformes directement lues

- **Oracc CAMS/GKAB**, édition créditée à Eleanor Robson, **P363353**, [notice de texte](https://oracc.museum.upenn.edu/cams/gkab/P363353) ; [archive JSON](https://oracc.museum.upenn.edu/json/cams-gkab.zip), fichiers `catalogue.json` et `corpusjson/P363353.json`. Repères : o 1–16, r 1–9 ; `date_of_origin=SE.147.02.10`, `date_remarks=165 BCE 16 May`.
- **eBL Fragmentarium**, **IM.65056**, [interface](https://www.ebl.lmu.de/fragmentarium/IM.65056), [JSON](https://www.ebl.lmu.de/api/fragments/IM.65056). Lecture de l’ATF, des traductions, de l’introduction et des notes. La notice renvoie notamment à van Dijk 1962, p. 46–52, et à *BagM Beih.* 2, no 89 ; ces imprimés ne sont pas présentés comme directement collationnés.
- **eBL Corpus, Adapa, L 1.7**, [notice JSON](https://www.ebl.lmu.de/api/texts/L/1/7), [MB](https://www.ebl.lmu.de/api/texts/L/1/7/chapters/MB/-), [SB](https://www.ebl.lmu.de/api/texts/L/1/7/chapters/SB/-). Numérotation et apparat consultés directement. La notice cite notamment Picchioni 1981 et Izre’el 2001 ; leurs livres ne sont pas revendiqués comme relus intégralement ici.
- **eBL, Catalogue assyrien des textes et auteurs, L 0.0 NA**, [JSON](https://www.ebl.lmu.de/api/texts/L/0/0/chapters/NA/-), l. 6 et d+21–22 ; référence à Mitto 2022, p. 122 et 129–130. **K 2248 o 6–7** et **K 9717 r 18–19** sont des témoins distincts de la liste d’Uruk.
- **CDLI**, [export de recherche Adapa](https://cdli.earth/search?simple-value%5B%5D=Adapa&simple-field%5B%5D=keyword&format=csv), champs `artifact_id`, `designation`, `provenience`, `period` ; rôle limité au contrôle de notices et à l’identification des résultats.

### Tradition grecque directement lue dans ses éditions numériques

- **Karl Müller, FHG II**, Paris, 1848, Bérose **fr. 1 §3–6**, p. 496–497, et **fr. 6**, p. 500 ; [DFHG, auteur Berosus Chaldaeus](https://www.dfhg-project.org/DFHG/digger.php?what%5B%5D=author%7CBEROSUS+CHALDAEUS&onoffswitch=on). La transcription contient l’appareil ancien : formes proposées et texte cité doivent rester distingués.
- **Karl Müller, FHG IV**, Paris, 1851, Abydène **fr. 1**, p. 280, et parallèle fr. 2, p. 281 ; [DFHG, auteur Abydenus](https://www.dfhg-project.org/DFHG/digger.php?what%5B%5D=author%7CABYDENUS&onoffswitch=on).
- **Eusèbe, *Chronique* I**, parallèle via Attalus, [pages 9, 13 et 31](https://www.attalus.org/translate/eusebius4.html), selon la pagination Schoene–Petermann ; [avertissement sur les relais de traduction](https://www.attalus.org/translate/eusebius.html). Source de contrôle de la branche arménienne, non édition philologique de son original grec perdu.
- **Stanley M. Burstein**, « Berossus », *Encyclopædia Iranica* IV/2, 1989, p. 165–166, mise à jour web 2016 : [texte lu](https://www.iranicaonline.org/articles/berossus-babylonian-4th-3rd-century-priest-chronicler-whose-work-has-some-bearing-on-iranian-history/). Utilisé pour la date de l’œuvre et la transmission, pas comme substitut aux mots grecs.

### Limite de la concordance

Ce travail **n’est pas une édition critique nouvelle ni une collation paléographique**. Il établit un réseau de passages vérifiables, signale les restaurations et évite de compter deux interfaces comme deux témoins. Les équivalences proposées au-delà des mots conservés sont explicitement étiquetées. Il ne reconstitue ni un original intégral de Bérose, ni une liste grecque unifiée par fusion d’Apollodore, Alexandre et Abydène.

### Exploitation du CSV

`concordance.csv` contient **34 lignes de données et 18 colonnes**, séparateur virgule, UTF-8 avec BOM ; champs textuels cités selon les règles CSV, sans formules. Une ligne correspond à un passage ou, pour **R01**, au rapprochement comparatiste explicitement étiqueté. Les entrées **A**, **U**, **C**, **G** correspondent aux sections 4–7 ; **R01** au rapprochement transversal de la section 8.

Colonnes : identifiant ; tradition ; noms attestés ; forme dans la source ; identifiant du témoin ; désignation ; passage dans l’édition ; coordonnées physiques ; date du témoin ; date de l’œuvre ou rédaction ; époque racontée ; rôle ; relations explicites ; contenu français ; statut de preuve ; limite ; URL de source ; référence complémentaire. Les dates du témoin, de l’œuvre et du temps raconté sont volontairement séparées. Les chaînes vides signifient « non renseigné / sans complément », jamais « absence antique démontrée ».
