# SDN_ADM1_18_STATES_TOPOJSON.json — note de dérivation

Date : 17 décembre 2026. Artefact géographique dérivé, utilisé par le visuel Shape Map du rapport v1.7. Ce n'est pas une source de données métier.

## Provenance
- Jeu de données HDX `cod-ab-sdn`, identifiant `a66a4b6c-92de-4507-9546-aa1900474180` (OCHA FISS ; source IMWG, OCHA ; licence CC BY-IGO).
- Version 01 (champ `version` = 1), revue le 30/09/2026, modifiée sur HDX le 08/12/2026.
- Fichier source : `06_REFERENCE_RAW/COD_AB_SDN/sdn_admin_boundaries.geojson.zip`, SHA-256 `0d2839eaaf297168387128e7099f5911dbac9d7c40840d631a9fc277bbe35c19` (identique au manifeste `COD_AB_MANIFEST.csv`), couche `sdn_admin1.geojson`.
- Le fichier RAW n'a pas été modifié : il a été décompressé hors du projet.

## Méthode
1. Sélection des entités `adm0_pcode` = `SDN` et `adm1_pcode` de `SDN.001` à `SDN.018` (18 entités). Exclusion de `XAB` (Abyei) et `XHT` (triangle de Hala'ib).
2. Conversion en TopoJSON sans simplification, sans quantification et sans fusion d'arcs : chaque anneau de polygone devient un arc. Les sommets sont ceux du GeoJSON COD-AB, sans aucune modification de coordonnée.
3. Orientation des anneaux : le GeoJSON COD-AB suit la norme RFC 7946 (contour extérieur antihoraire). Le rendu de la Shape Map (d3-geo) attend la convention inverse (contour extérieur horaire) ; sans correction, chaque État est dessiné comme « le globe moins l'État ». Chaque contour extérieur est donc parcouru en sens inverse (aucun trou dans la source). Seul l'ordre de lecture des sommets change.
4. Objet unique `SDN_ADM1` (GeometryCollection de 18 MultiPolygon). Identifiant de chaque géométrie : le P-code COD-AB (`adm1_pcode`), également conservé en propriété.
5. Propriétés de traçabilité conservées : `adm1_pcode`, `adm1_name` (nom anglais COD-AB), `adm1_name1` (nom arabe), `adm0_pcode`, `adm0_name`, `version`, `valid_from`. Aucun libellé français n'est stocké dans le fichier : les libellés affichés viennent de `DIM_GEOGRAPHY[adm1_name_fr]`.

## Contrôles (tous conformes)
- 18 géométries, 18 P-codes distincts, aucun manquant, aucun doublon, identiques à la nomenclature `SDN.001`–`SDN.018`.
- Aucun code `XAB` ni `XHT` ; toutes les géométries ont `adm0_pcode` = `SDN` (aucune géométrie du Soudan du Sud).
- Aucune géométrie vide ; les 18 géométries reconstruites sont valides.
- Sommets identiques à la source pour les 18 États (même nombre, mêmes valeurs, ordre inversé) ; contours extérieurs dans le sens horaire ; différence de surface nulle.
- Recouvrement avec Abyei et avec Hala'ib : 0 ; union des 18 États = polygone national COD-AB (différence nulle).
- SHA-256 du fichier : `5a2ec542cc6ae26278b4db37faa0eae376171834342b6102c3487432a0a1a09d`.

## Intégration Power BI
Lors de l'import, Power BI enregistre une copie réindentée du fichier dans les ressources du rapport. Dans cette copie, quelques coordonnées sont réécrites avec un chiffre décimal de moins (écart maximal constaté : 7 × 10⁻¹⁵ degré, sans effet géométrique).

## Avertissements COD-AB à respecter
Les noms et limites n'impliquent aucune reconnaissance officielle par les Nations Unies. La frontière entre le Soudan et le Soudan du Sud n'est pas déterminée. Le statut final de la zone d'Abyei n'est pas déterminé.
