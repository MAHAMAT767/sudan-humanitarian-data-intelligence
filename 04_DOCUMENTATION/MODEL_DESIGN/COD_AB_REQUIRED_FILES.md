# COD_AB_REQUIRED_FILES — fichiers de référence géographique à collecter (NON téléchargés)
Version 0.1 — 10 décembre 2026. Liste préparée à partir des métadonnées officielles HDX (API CKAN `package_show`, lues le 10/12/2026). **Aucun fichier n'a été téléchargé.** La collecte nécessite votre approbation explicite.

## 1. Dataset officiel COD-AB
| Élément | Valeur (métadonnées HDX) |
|---|---|
| Titre | Sudan - Subnational Administrative Boundaries |
| Page officielle | https://data.humdata.org/dataset/cod-ab-sdn |
| Organisation HDX | OCHA Field Information Services Section (FISS) |
| Source | Information Management Working Group (IMWG), OCHA ; contribution OCHA ROSEA |
| Licence | CC BY-IGO |
| Niveaux annoncés | Admin 0-2. La description indique « Admin 1 : 18 State ; Admin 2 : 188 Locality » |
| Dates annoncées | Revue d'exactitude et de complétude : 30/09/2026 ; validité pour usage humanitaire : 31/08/2020 ; limites créées par la source : 13/08/2013 |
| Dernière modification HDX | 08/12/2026 |
| Avertissements officiels | Les noms et limites n'impliquent aucune reconnaissance par l'ONU ; la frontière Soudan / Soudan du Sud n'est pas déterminée ; le statut d'Abyei n'est pas déterminé ; arcs de Bir Tawil et du triangle de Halayib ajoutés pour la cartographie (admLevel 81/82), qui ne sont pas des limites administratives OCHA |

## 2. Fichiers nécessaires
| Priorité | Fichier | Format | Taille | Dernière modif. HDX | Usage prévu | URL officielle |
|---|---|---|---|---|---|---|
| **1 – requis** | `sdn_admin_boundaries.xlsx` | XLSX | 43 818 o | 08/12/2026 | Table tabulaire des P-codes et noms admin0-2 → future DIM_GEOGRAPHY (référentiel maître) | https://data.humdata.org/dataset/a66a4b6c-92de-4507-9546-aa1900474180/resource/4e77f46c-753e-4976-b4d1-19e955394813/download/sdn_admin_boundaries.xlsx |
| **2 – requis pour les cartes** | `sdn_admin_boundaries.geojson.zip` | GeoJSON (zip) | 1 366 705 o | 08/12/2026 | Polygones admin1/admin2 pour les visuels cartographiques (dans 03_GEOGRAPHIC_DATA) | https://data.humdata.org/dataset/a66a4b6c-92de-4507-9546-aa1900474180/resource/24b6b839-9cf3-4c91-b3bf-66c5aad9adfd/download/sdn_admin_boundaries.geojson.zip |
| 3 – optionnel | `sdn_admin_boundaries.shp.zip` | Shapefile (zip) | 1 297 399 o | 08/12/2026 | Usage SIG (QGIS / ArcGIS), non nécessaire pour Power BI | https://data.humdata.org/dataset/a66a4b6c-92de-4507-9546-aa1900474180/resource/4999cd36-aa21-4e89-b091-bb9e767d6551/download/sdn_admin_boundaries.shp.zip |
| 4 – optionnel | `sdn_admin_boundaries.gdb.zip` | Geodatabase (zip) | 757 675 o | 08/12/2026 | Usage SIG, non nécessaire | https://data.humdata.org/dataset/a66a4b6c-92de-4507-9546-aa1900474180/resource/7651165b-65dd-46d3-827b-297902bb335a/download/sdn_admin_boundaries.gdb.zip |

Recommandation : collecter les fichiers **1 et 2** seulement, avec la même procédure que la collecte pilote (vérification de la page officielle, empreinte SHA-256 à la source et en local, copie inchangée dans `01_RAW_DATA/HDX/COD_AB/`).

## 3. Source complémentaire, à décider séparément : COD-PS (population)
Page : https://data.humdata.org/dataset/cod-ps-sdn. Organisation HDX : UNFPA ; source : Central Bureau of Statistics (CBS) Sudan ; licence **CC BY** ; population projetée pour **2025** ; dernière modification HDX le 29/12/2025.
| Fichier | Format | Taille | Usage possible |
|---|---|---|---|
| `sdn_admpop_2025.xlsx` | XLSX | 91 670 o | Population par admin0-2, sexe et âge (2025) |
| `sdn_admpop_adm2_2025.csv` / `_adm1_` / `_adm0_` | CSV | 73 898 / 7 987 / 919 o | Idem, par niveau |
| `sdn_2025_technical_accompanying_note.pdf`, `2025-sdn-cod-ps-end_user_release_note.pdf` | PDF | 1,6 Mo / 0,7 Mo | Méthodologie |
| `sdn_admgz_2020.xlsx` | XLSX | 25 499 o | Gazetteer admin0-2 (2020), utile pour les noms alternatifs |
⚠ Le COD-PS introduirait une **4e population de référence** (après HNO 51,7 M, JIAF 47,7 M et IPC 47,5 M). Il n'est **pas recommandé** pour la v1, sauf décision explicite sur son usage. Sur HDX, les ressources 2025 (xlsx, csv adm2/adm0, PDF) apparaissent **deux fois** avec des identifiants différents : la ressource à retenir sera à confirmer.

## 4. Points à vérifier dès l'ouverture des fichiers COD-AB (avant toute intégration)
1. **Nombre d'entités** : la description COD-AB annonce 18 États et 188 localités, mais l'avertissement du COD-PS indique que le COD-AB comprend **19 / 189** entités (Abyei inclus). Il faut compter les entités réelles et identifier Abyei.
2. Format des P-codes (`SDnn`, `SDnnnnn`), comparé à la DTM (185 codes), au JIAF (188 codes) et au caseload.
3. Noms officiels des 3 localités dont l'orthographe diffère entre DTM et JIAF (SD02169, SD15031, SD15033).
4. Présence et code des deux localités `Ar Rahad` (SD12084, SD13030).
5. Champs de date et de version dans la table (validité, référence).
6. Concordance des 3 localités JIAF absentes de la DTM (SD07091, SD07096, SD07099).
7. Taille et géométrie du GeoJSON. La simplification ou la conversion TopoJSON pour les cartes Power BI sera une **transformation**, à faire seulement dans `03_GEOGRAPHIC_DATA` après approbation.
