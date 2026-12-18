# Rapport d'audit — COD-AB Soudan (référentiel géographique)
Date : 10 décembre 2026 (UTC). Mission limitée à la collecte et à l'audit du COD-AB, en lecture seule. Aucune transformation n'a été faite. Les 11 fichiers RAW du pilote sont inchangés (SHA-256 vérifiés). Les 5 documents de conception n'ont pas été modifiés.
Emplacement des fichiers : `06_REFERENCE_RAW/COD_AB_SDN/` (dossier séparé du pilote), avec `COD_AB_MANIFEST.csv`.

## 1. Références officielles
| Élément | Valeur |
|---|---|
| Jeu de données | `cod-ab-sdn`, identifiant `a66a4b6c-92de-4507-9546-aa1900474180` : « Sudan - Subnational Administrative Boundaries » |
| Organisation HDX | OCHA Field Information Services Section (FISS), `ocha-fiss` |
| Source déclarée | Information Management Working Group (IMWG), OCHA ; contribution OCHA ROSEA |
| Niveau COD | `cod-ab`. Le jeu fait partie de « Global Subnational Administrative Boundaries » |
| Version déclarée | « version 01 » ; champ `version` = 1 dans les fichiers |
| Dates déclarées | Revue : 30/09/2026 ; validité pour usage humanitaire : 31/08/2020 ; limites créées : 13/08/2013 ; `dataset_date` du 2020-08-31 au 2026-09-30 ; dernière modification le 08/12/2026 ; prochaine échéance le 30/09/2027 |
| Ressource 1 | `sdn_admin_boundaries.xlsx`, id `4e77f46c-753e-4976-b4d1-19e955394813`, 43 818 o, modifiée le 08/12/2026 02:26:10 UTC |
| Ressource 2 | `sdn_admin_boundaries.geojson.zip`, id `24b6b839-9cf3-4c91-b3bf-66c5aad9adfd`, 1 366 705 o, modifiée le 08/12/2026 02:26:09 UTC |
| Service des fichiers | URL HDX, redirigée vers le stockage officiel `hdx-production-filestore` (S3) |

## 2. Licence
- **CC BY-IGO** (`cc-by-igo`, http://creativecommons.org/licenses/by/3.0/igo/legalcode). La licence est déclarée **au niveau du jeu de données** ; les ressources n'ont pas de licence propre et en héritent.
- Le champ CKAN `isopen` vaut `false`. C'est le classement habituel de HDX pour CC BY-IGO ; la licence permet la réutilisation **avec attribution**.
- Avertissements officiels à reproduire sur toute carte : les noms et limites n'impliquent aucune reconnaissance par l'ONU ; la frontière Soudan / Soudan du Sud n'est pas déterminée ; le statut d'Abyei n'est pas déterminé ; les arcs de Bir Tawil et de Hala'ib servent à la cartographie et ne sont pas des limites administratives OCHA.

## 3. Intégrité
| Fichier | SHA-256 source = local | Taille = métadonnées | Champ `hash` HDX |
|---|---|---|---|
| xlsx | ✅ `0396bf6b…fa49d074` | ✅ 43 818 | ⚠ `1fb56f92…` ≠ MD5 local `924f6a4c…` (voir §6) |
| geojson.zip | ✅ `0d2839ea…be35c19` | ✅ 1 366 705 | `09e0161e` (8 caractères, format non comparable) |

## 4. Résultats des contrôles
### 4.1 Contenu
- **XLSX**, 5 feuilles : `sdn_admin0` (3 lignes × 17 colonnes), `sdn_admin1` (20 × 24), `sdn_admin2` (190 × 31), `sdn_adminlines` (415 × 17), `sdn_adminpoints` (207 × 8). Pas de feuille masquée, pas de cellule fusionnée.
- **GeoJSON** (archive de 5 fichiers) : `sdn_admin0` (3 MultiPolygon), `sdn_admin1` (20), `sdn_admin2` (190), `sdn_adminpoints` (207 Point), `sdn_adminlines` (415 MultiLineString). Système de coordonnées CRS84 (WGS84 lon/lat). Emprise de 21,815 à 38,580 E et de 8,638 à 23,147 N.
- **Niveaux administratifs** : 0, 1 et 2. Pas de niveau 3.

### 4.2 Effectifs
| Niveau | Lignes du fichier | Entités soudanaises (`level` = niveau) | Lignes spéciales (`level` = 0) |
|---|---|---|---|
| admin0 | 3 | 1 (`SDN` Sudan) | `XAB` Abyei, `XHT` Hala'ib Triangle |
| admin1 | 20 | **18 États** (`SDN.001` à `SDN.018`) | `XAB`, `XHT` (répétés) |
| admin2 | 190 | **188 localités** | `XAB`, `XHT` (répétés) |

### 4.3 P-codes et identifiants
- **Format officiel actuel** : `SDN.001` (admin1) et `SDN.001.001` (admin2). Les codes historiques (`SD01`, `SD01001`) sont conservés dans `adm1_srcid` et `adm2_srcid`, conformément à la méthodologie déclarée (« Source unit codes are kept as srcid »).
- Unicité : `adm2_pcode` 190/190 uniques ; `adm2_srcid` 188/188 uniques parmi les localités soudanaises ; `adm1_pcode` et `adm1_srcid` 18/18 uniques. **0 doublon de clé, 0 ligne dupliquée** dans les feuilles admin0 à admin2.
- Hiérarchie cohérente : le préfixe de chaque P-code admin2 est égal à son P-code admin1 (`SDN.xxx`), et le préfixe de son `srcid` est égal à `adm1_srcid` (188/188).
- Nom de localité en double : `Ar Rahad` existe deux fois (`SDN.012.012` / SD12084 à Gedaref ; `SDN.013.008` / SD13030 au Kordofan du Nord). Ce sont deux entités distinctes, déjà repérées dans le JIAF.

### 4.4 Valeurs manquantes (feuilles admin0 à admin2)
- Toujours vides (colonnes prévues mais non renseignées) : `*_name2`, `*_name3`, `*_type`, `updated`, `valid_to`, `lang2`, `lang3`, `adm0_name1`.
- Partiellement vides : `adm1_name1` et `adm2_name1` (nom en arabe), `lang1` et `valid_from` manquent **uniquement** pour les 2 lignes spéciales XAB et XHT.
- Feuille `sdn_adminlines` (hors périmètre analytique) : 33 lignes entièrement dupliquées, et 31 segments sans entité B (frontières externes).

### 4.5 Cohérence entre le tableur et les géométries
- Mêmes ensembles de P-codes dans le XLSX et le GeoJSON, à chaque niveau (3 / 20 / 190).
- Les attributs sont **identiques** à tous les niveaux. La seule différence est le type de `adm0_srcid` (texte dans le GeoJSON, entier dans le XLSX) pour des valeurs égales.
- Géométries : 0 invalide, 0 vide. Les 188 localités sont incluses dans leur État parent. **Aucun chevauchement** entre localités. La somme des surfaces des localités est égale à la surface de chaque État (écart de 0,0 %). La somme des 18 États (1 844 187 km²) est égale à la surface de l'admin0 SDN.
- Points (`adminpoints`) : 188 localités, 18 États et 1 point pays. Pas de point pour XAB ni XHT.
- Volume des géométries : environ 41 700 sommets pour admin2. Le fichier n'a pas été simplifié ni converti (ce serait une transformation non autorisée).

## 5. Traitement d'Abyei
- Abyei est codé **`XAB`** comme une **entité de niveau 0 distincte** du Soudan (`adm0_pcode` = XAB, `adm0_srcid` = 100), et non comme un État ou une localité soudanaise.
- Il apparaît en ligne « spéciale » (`level` = 0) dans les feuilles admin1 et admin2, avec P-code `XAB` et sans date `valid_from` ni nom arabe.
- Surface : 10 489 km². Abyei **ne chevauche pas** le polygone SDN et touche l'État du Kordofan occidental (`SDN.018`, SD18).
- Il est exclu des 18 États et des 188 localités, et de la surface nationale SDN.
- Le **triangle de Hala'ib** (`XHT`, 17 707 km²) suit exactement le même traitement.
- Comparaison avec les autres sources : la DTM et le JIAF n'ont aucun code Abyei (tous leurs codes sont `SDnn…`). L'IPC publie une unité « Abyei PCA » (rattachée à West Kordofan) que le COD-AB ne classe pas sous le Soudan.

## 6. Écarts entre métadonnées et fichiers
| # | Métadonnée | Constat dans les fichiers | Gravité |
|---|---|---|---|
| E-1 | Description COD-AB : « Admin 1 : 18 State ; Admin 2 : 188 Locality » | ✅ **Confirmé** pour les entités soudanaises. Mais les feuilles contiennent 20 et 190 lignes, à cause des 2 entités spéciales XAB et XHT | Faible : à filtrer explicitement par `adm0_pcode` = 'SDN' ou `level` |
| E-2 | Avertissement du COD-PS : « COD-AB admin1 : 19 entités, admin2 : 189 » (Abyei inclus) | ❌ **Non conforme à la version actuelle** : on trouve 18 + 2 (Abyei **et** Hala'ib), soit 20 / 190. L'avertissement du COD-PS semble décrire une version antérieure, avec Abyei seul et des codes SD | Faible, mais confirme qu'il ne faut pas utiliser le COD-PS comme référence de comptage |
| E-3 | Les P-codes « historiques » de type SD01001, mentionnés dans les documents de conception v0.2 | Ce ne sont **plus** les P-codes officiels. Ils sont dans `srcid` ; les P-codes officiels sont `SDN.xxx.xxx` | **Important** : voir §7 et la demande d'arbitrage |
| E-4 | Champ `hash` HDX du XLSX : `1fb56f92339f993f787d2eea41593ee4` | MD5 réel du fichier servi : `924f6a4cd32c4dd4f8365d024889a69c`. Le SHA-256 entre la source et le local est identique | Faible : métadonnée HDX probablement obsolète. L'intégrité du fichier reçu n'est pas en cause |
| E-5 | Description de l'avertissement : arcs de Bir Tawil (81) et Hala'ib (82) | Hala'ib existe aussi comme polygone `XHT` en admin0 à admin2 | Information |
| E-6 | `updated`, `valid_to` | Toujours vides | Information |

## 7. Compatibilité des P-codes avec la DTM et le HNO
| Source | Codes | Correspondance avec `adm2_pcode` (SDN.xxx.xxx) | Correspondance avec `adm2_srcid` (SDnnnnn) | Noms différents |
|---|---|---|---|---|
| DTM, déplacés (admin2) | 185 | **0** | **185 / 185** | 1 : SD02169 `Al lait` (DTM) / `Al Lait` (COD), casse seulement |
| DTM, retournés (admin2) | 84 | 0 | **84 / 84** | 0 |
| JIAF / caseload (admin2) | 188 | 0 | **188 / 188** (le même ensemble que le COD-AB) | 2 : SD15031 `Janub Aj Jazirah` / COD `Janub Al Jazirah` ; SD15033 `Sharg Aj Jazirah` / COD `Sharg Al Jazirah` |
| DTM et JIAF (admin1) | 18 | 0 | **18 / 18** (`adm1_srcid`) | 0 |
- Les 3 localités COD absentes de la DTM (SD07091 Um Durein, SD07096 Heiban, SD07099 Al Buram, au Kordofan du Sud) sont présentes dans le JIAF : elles n'ont simplement pas de déplacés recensés.
- **Conclusion** : la correspondance est complète et sans ambiguïté, mais **seulement par le champ officiel `srcid`**, pas par le P-code officiel actuel.

## 8. Limites qui conditionnent l'intégration
1. **Clé de raccordement (arbitrage requis)** : la décision O-02 prévoyait un raccordement « par identité exacte de P-code ». Or les codes de la DTM et du HNO ne sont égaux qu'au `srcid` du COD-AB, pas à son `adm2_pcode`. Deux options :
   - (A) Accepter `adm2_srcid` comme clé de raccordement officielle. Ce champ est publié dans le COD-AB lui-même : il n'y a donc pas de supposition. La clé maître de DIM_GEOGRAPHY resterait `adm2_pcode` (SDN.xxx.xxx).
   - (B) Refuser ce raccordement et laisser les géographies sources non réconciliées.
2. Les lignes spéciales XAB et XHT doivent être exclues explicitement (filtre `adm0_pcode` = 'SDN') de toute dimension « Soudan ». Leur traitement dans les visuels (affichées comme « statut non déterminé » ou masquées) est à décider.
3. Le nom de référence à afficher (COD-AB ou source) doit être décidé pour les 3 localités dont l'orthographe diffère.
4. Les cartes Power BI exigeront plus tard une conversion ou une simplification des géométries (TopoJSON pour Shape Map, par exemple). C'est une transformation non autorisée à ce stade.
5. Les avertissements de non-reconnaissance (ONU, frontière Soudan / Soudan du Sud, Abyei) doivent accompagner toute carte publiée, avec l'attribution CC BY-IGO.
6. Le COD-AB n'a pas de niveau admin3. L'IPC (zones et sites de déplacés) reste non rattaché, conformément à D-05.
