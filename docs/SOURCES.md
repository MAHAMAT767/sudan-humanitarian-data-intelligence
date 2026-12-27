# Sources et conditions de réutilisation

**État documentaire au 18 décembre 2026.** Les licences doivent être vérifiées au niveau du jeu de données et de la ressource exacte, et non déduites uniquement du nom de l'organisation.

## OCHA — Financial Tracking Service (FTS)

- Jeu de données HDX : *Sudan - Requirements and Funding Data* (`sdn-requirements-and-funding-data`).
- Licence déclarée sur HDX : CC BY-IGO (texte de référence HDX : CC BY 3.0 IGO).
- Instantané utilisé dans le projet : ressources datées sur HDX du 08/12/2026 à 05:24 (horodatage HDX, fuseau non précisé), téléchargées le 08/12/2026 entre 19:22 et 19:26 UTC :
  - `fts_requirements_funding_sdn.csv` — `5eb500dd-346e-4364-816e-e9ae5d7da629`
  - `fts_requirements_funding_cluster_sdn.csv` — `34c95544-4236-40c0-ba43-4ece232c88c1`
  - `fts_requirements_funding_globalcluster_sdn.csv` — `fe14233c-2fe3-4cc8-aa06-c4cd6574a916`
  - `fts_incoming_funding_sdn.csv` — `9ba745ac-6bff-4b59-b020-e6eb50751fa6`
- Ces identifiants sont restés les mêmes lorsque HDX a mis à jour les ressources le 17/12/2026 : c'est la date de l'instantané, et non l'identifiant seul, qui définit la version utilisée.
- Conditions FTS : citer le Financial Tracking Service, la date de publication et l'URL de la source. Pour les données modifiées ou combinées, les conditions FTS demandent une mention du type : « [YOU/YOUR ORGANIZATION]... based on Financial Tracking Service (FTS), [DATE], [URL]. »
- Mention à utiliser pour tout contenu FTS modifié ou combiné publié à l'avenir : « … based on Financial Tracking Service (FTS), 08/12/2026, https://fts.unocha.org/ ». Les données FTS ont été transformées dans le projet complet ; aucune donnée FTS n'est incluse dans ce paquet.
- Source : https://fts.unocha.org/
- Conditions : https://fts.unocha.org/content/terms-use
- Fiche HDX : https://data.humdata.org/dataset/sdn-requirements-and-funding-data

Les données FTS évoluent. Les dates et valeurs d'un instantané historique ne doivent pas être présentées comme des données actuelles.

## OCHA / IMWG — limites administratives COD-AB du Soudan

- Jeu de données HDX : *Sudan - Subnational Administrative Boundaries* (`cod-ab-sdn`).
- Version utilisée dans le projet : version 01 ; licence déclarée sur HDX : CC BY-IGO (texte de référence HDX : CC BY 3.0 IGO).
- Ressources du snapshot du projet (datées sur HDX du 08/12/2026, téléchargées le 10/12/2026) :
  - XLSX `sdn_admin_boundaries.xlsx` — `4e77f46c-753e-4976-b4d1-19e955394813`
  - GeoJSON `sdn_admin_boundaries.geojson.zip` — `24b6b839-9cf3-4c91-b3bf-66c5aad9adfd`
- Le 18/12/2026 à 15:45 (horodatage HDX, fuseau non précisé), HDX a republié le jeu avec de nouvelles ressources (GDB `7651165b-65dd-46d3-827b-297902bb335a`, SHP `cce3fe5b-efc6-4d98-a4f2-3a56b03644d4`, GeoJSON `4efc5d5b-3491-48c5-87bf-b80fe8801e37`, XLSX `095c5787-8215-4d0a-8f78-ca1f72f4088a`). Ces ressources sont distinctes du snapshot du projet, qui n'a pas été mis à jour.
- Source : https://data.humdata.org/dataset/cod-ab-sdn
- Texte de licence : https://creativecommons.org/licenses/by/3.0/igo/legalcode

Les adaptations éventuelles doivent être signalées et attribuées conformément à la licence. Les avertissements géographiques officiels de la ressource doivent être conservés avec les fichiers dérivés. L'utilisation des noms ou logos des organisations ne doit pas suggérer une approbation ou un partenariat officiel.

**Avertissement officiel affiché sur HDX (texte original, consulté le 18/12/2026) :**

> « The state boundaries and names assigned to the states does not imply official endorsement or acceptance by the United Nations. Final boundary between the Republic of Sudan and the Republic of South Sudan has not yet been determined. Final status of the Abyei area is not yet determined. »
>
> — OCHA / HDX, *Sudan - Subnational Administrative Boundaries* : https://data.humdata.org/dataset/cod-ab-sdn

## HNRP / JIAF — besoins humanitaires

Deux jeux de données HDX sont utilisés dans le projet complet :
- *Sudan: JIAF Humanitarian Needs and Response Plan* (`sdn-jiaf-humanitarian-needs-pin-and-severity`) — organisation HDX : OCHA Sudan — https://data.humdata.org/dataset/sdn-jiaf-humanitarian-needs-pin-and-severity ;
- *Sudan: Humanitarian Needs* (`sudan-humanitarian-needs`) — organisation HDX : OCHA Humanitarian Programme Cycle Tools (HPC Tools) — https://data.humdata.org/dataset/sudan-humanitarian-needs.

Pour ces deux jeux, HDX affiche « Creative Commons Attribution International (CC BY) », **sans numéro de version confirmé**, et indique « Humanitarian partners » comme source. L'absence de version confirmée ne vaut pas autorisation de réutilisation.

**Aucune donnée ni extraction HNRP/JIAF n'est incluse dans ce paquet.** Deux captures d'écran du rapport Power BI montrant des visualisations dérivées de ces données sont incluses dans `docs/images`, avec attribution. La licence et l'attribution devront être confirmées au niveau des ressources exactes avant toute ouverture publique du dépôt.

## IPC — sécurité alimentaire

Le jeu de données HDX *Sudan: Acute Food Insecurity Country Data* affiche `other-pd-nr` / domaine public sans restriction (CC0) dans les métadonnées HDX consultées. Des conditions IPC consultées séparément mentionnent CC BY-NC-SA 3.0 IGO. La portée de ces conditions et leur articulation avec les ressources HDX n'ont pas été confirmées par l'IPC.

Lors de la consultation du 18/12/2026, la page des conditions IPC n'a pas pu être consultée directement (vérification de sécurité du site). Son contenu n'a été obtenu qu'indirectement, sans garantie qu'il corresponde à la version actuellement en ligne ni qu'il soit complet. La version obtenue, mise à jour le 27/05/2022, indique notamment :
- que les résultats IPC sont placés sous CC BY-NC-SA 3.0 IGO ;
- le format d'attribution exigé : « IPC, License: CC BY-NC-SA 3.0 IGO, [date the data was last updated] (in the following format DD-MM-YEAR) » ;
- l'interdiction de toute utilisation des données IPC à des fins militaires.

**Le conflit entre la licence HDX (CC0) et les conditions IPC (CC BY-NC-SA 3.0 IGO) est NON RÉSOLU.** Le projet ne choisit aucune licence à la place du fournisseur.

**Décision de prudence : IPC est exclu de cette documentation publique préparatoire** jusqu'à réception d'une clarification écrite de l'IPC.

Sources :
- HDX : https://data.humdata.org/dataset/sudan-acute-food-insecurity-country-data
- IPC : https://www.ipcinfo.org/
- Conditions IPC (version mise à jour le 27/05/2022, consultée le 18/12/2026) : https://www.ipcinfo.org/ipcinfo-website/privacy-policy/
- Texte CC BY-NC-SA 3.0 IGO : https://creativecommons.org/licenses/by-nc-sa/3.0/igo/

## OIM — DTM

Les informations DTM ne sont pas incluses dans ce paquet. Les conditions applicables à la ressource exacte et la portée des conditions générales du site DTM n'ont pas été résolues dans le contrôle documentaire.

Source générale : https://dtm.iom.int/sudan

## Règle d'utilisation

Cette liste est un registre de provenance, pas une autorisation générale. Avant de redistribuer un fichier, un extrait, une traduction, une carte, un indicateur ou une visualisation, vérifier :
1. l'identifiant exact du jeu de données et de la ressource ;
2. la licence indiquée sur la ressource au moment de l'utilisation ;
3. les conditions spécifiques du fournisseur ;
4. les exigences d'attribution et de mention des modifications ;
5. les éventuelles restrictions non commerciales ou de partage à l'identique.
