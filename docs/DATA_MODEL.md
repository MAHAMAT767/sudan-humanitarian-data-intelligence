# Présentation du modèle analytique

## État du modèle

Le rapport Power BI de référence v1.8.1 a été contrôlé comme identique à v1.8 sur le plan du modèle analytique.

Caractéristiques vérifiées :
- 10 tables ;
- 6 relations ;
- 8 mesures ;
- 155 colonnes déclarées dans la définition du modèle ;
- aucune colonne calculée.

Ces nombres décrivent la structure technique du modèle et ne constituent pas une autorisation de redistribuer les données ou le fichier Power BI.

## Limites de cette documentation publique

Cette note ne publie pas :
- les fichiers du modèle ;
- les données chargées dans les tables ;
- les expressions DAX complètes ;
- les valeurs ou résultats des indicateurs ;
- les données IPC ou DTM ;
- les chemins de fichiers internes ou les détails d'accès aux sources.

Le modèle complet dépend de plusieurs jeux de données dont les droits de réutilisation ne sont pas tous clarifiés. Cette note se limite donc à décrire son existence et sa structure générale.

## Principes de conception

- Séparer les dimensions descriptives des tables de faits.
- Éviter les relations ambiguës et les relations directes entre tables de faits.
- Conserver des périmètres géographiques propres à chaque source.
- Ne pas créer de filtre transversal entre sources sans correspondance géographique et temporelle validée.
- Définir chaque mesure avec son périmètre, son unité, sa période et ses exclusions.
- Vérifier les résultats après toute modification du modèle.

## Versions

- v1.8 : version de référence contrôlée.
- v1.8.1 : correction des en-têtes de cinq pages du rapport ; modèle inchangé par rapport à v1.8.

Le fichier PBIX n'est pas inclus dans cette documentation.
