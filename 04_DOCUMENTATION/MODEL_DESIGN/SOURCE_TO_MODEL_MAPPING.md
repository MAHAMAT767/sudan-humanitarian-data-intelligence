# SOURCE_TO_MODEL_MAPPING — matrice colonne source → table cible
Version **0.3** — 10 décembre 2026 (correspondance géographique cible selon O-02, résolue ; voir OPEN_QUESTIONS_AND_RISKS §2.1 et STAR_SCHEMA_DESIGN §0). Arbitrages O-15 et O-16 inscrits le 11/12/2026 (voir OPEN_QUESTIONS_AND_RISKS §6) : §4 et §6 actualisés. Décisions 5B-D01 à 5B-D06 du 11/12/2026 : voir OPEN_QUESTIONS_AND_RISKS §7 (renvois ciblés aux l.54, 111, 125 et 131). Le 12/12/2026 (mission 5F) : l.105 et l.129, aucune relation DIM_CLUSTER → FACT_FUNDING en v1 (STAR_SCHEMA_DESIGN §4.2 et §5.1).
Le 13/12/2026 (mission 6A-D) : §7 ajouté (correspondance valeurs sources → clés → tables de référence françaises → colonnes ajoutées ; statuts du §6 inchangés). §1 à §6 inchangés.
Le 18/12/2026 (mission documentaire post-v1.7) : §8 ajouté (chaîne COD-AB ADM1 → ressource cartographique → carte des 18 États du PBIX v1.7). §1 à §7 inchangés.
Le 18/12/2026 (mission de cohérence documentaire) : notes d'état datées ajoutées à la fin des §1, §2 et §5. Les correspondances de conception sont conservées ; aucune correspondance ni aucun statut du §6 n'est modifié.
Historique : la v0.2 intégrait les décisions D-01 à D-07 du 10/12/2026, détaillées dans STAR_SCHEMA_DESIGN §0. Document de conception uniquement : aucune transformation n'a été réalisée.

**Changements de la v0.2** :
- Géographie : pas de DIM_GEOGRAPHY maître en attendant le COD-AB. Les clés pointent vers DIM_GEO_DTM ou DIM_GEO_HNO (D-01).
- Populations : clés DTM_* et JIAF_* distinctes (D-02).
- IPC : niveaux national et État dans FACT_FOOD_SECURITY ; zones dans FACT_FOOD_SECURITY_AREA, sans lien géographique (D-05).
- Ajout du §6, correspondance des clusters JIAF ↔ FTS avec statut (D-07).
Légende de la colonne « Rôle » :
- **K** = clé ou attribut de liaison
- **M** = mesure (valeur numérique)
- **A** = attribut descriptif
- **C** = contrôle seulement (non chargé dans le modèle)
- **X** = exclu (vide, redondant ou ambigu)
- **⚠** = décision humaine requise (voir OPEN_QUESTIONS_AND_RISKS)

Les noms de tables cibles reprennent le modèle conceptuel validé. Les tables proposées **en plus** sont marquées ➕ et doivent être approuvées.

## 1. DTM → FACT_DISPLACEMENT
Proposition ⚠ (Q-03) : scinder FACT_DISPLACEMENT en deux grains, car les ménages et la nationalité n'existent pas par État d'origine.
- **FACT_DISPLACEMENT** (grain : localité × type de population × date du snapshot) : individus, ménages, nationalité.
- ➕ **FACT_DISPLACEMENT_ORIGIN** (grain : localité × type de population × État d'origine ou de déplacement antérieur × date du snapshot) : individus seulement.

| Feuille | Colonne exacte | Rôle | Table cible | Colonne cible proposée | Remarque |
|---|---|---|---|---|---|
| IDPs ADMIN2 | `LOCALITY_ CODE` | K | FACT_DISPLACEMENT(+ORIGIN) → DIM_GEO_DTM | DTM_Admin2_PCode | Lieu actuel des déplacés. Identifiant **propre à la DTM** (D-01). Code source conservé. Correspondance cible : COD-AB `adm2_srcid` → clé maître `adm2_pcode` (O-02) ; non implémentée. |
| IDPs ADMIN2 | `STATE CODE`, `STATE OF DISPLACEMET`, `LOCALITY OF DISPLACEMENT` | A | DIM_GEO_DTM | DTM_Admin1_PCode, DTM_Admin1_Name, DTM_Admin2_Name | Nom d'affichage : COD-AB `adm2_name`. Écart constaté : SD02169 `Al lait` (DTM) / `Al Lait` (COD-AB). Nom source conservé. |
| IDPs ADMIN2 | `IDPs` | M | FACT_DISPLACEMENT | Individuals | PopGroup_Key = `DTM_IDP` |
| IDPs ADMIN2 | `HHs` | M | FACT_DISPLACEMENT | Households | Non croisable avec l'origine |
| IDPs ADMIN2 | `SUDANESE` / `NON SUDANESE` | M | FACT_DISPLACEMENT | Individuals_Sudanese / Individuals_NonSudanese | Sous-totaux, non additionnables avec Individuals |
| IDPs ADMIN2 | `Aj Jazirah` … `White Nile` | M (après dépivotage) | FACT_DISPLACEMENT_ORIGIN | Individuals + Origin_Admin1_Key | Nom d'État en en-tête → P-code via la feuille ADMIN1 du **même** fichier (⚠ Q-04) |
| RET ADMIN2 | `Locality Code` | K | idem → DIM_GEO_DTM | DTM_Admin2_PCode | Lieu de retour. Code source conservé. Correspondance cible : COD-AB `adm2_srcid` → clé maître `adm2_pcode` (O-02) ; non implémentée. |
| RET ADMIN2 | `INDs`, `HHs` | M | FACT_DISPLACEMENT | Individuals, Households | PopGroup_Key = `DTM_RETURNEE` |
| RET ADMIN2 | `Aj Jazirah` … `White Nile` | M | FACT_DISPLACEMENT_ORIGIN | Individuals + Origin_Admin1_Key | Sens : **État de déplacement antérieur** |
| RET ADMIN2 | `Returned from outside Sudan` | M | FACT_DISPLACEMENT_ORIGIN | Individuals, Origin = membre spécial `ABROAD` | Sans P-code, membre non géographique (⚠ Q-05) |
| RET ADMIN2 | `Total` | X | — | — | Identique à `INDs` |
| Les 2 feuilles ADMIN1 | toutes | C | — | — | Contrôle de réconciliation : somme admin2 = admin1 = Grand Total |
| Lignes `Grand Total`, titre, HXL | — | C | — | — | Exclues à la lecture (le fichier RAW n'est pas modifié) |
| `Read Me` | texte | A | DIM_SOURCE | Citation, Terms_URL | |
| (titre des feuilles) | `27-Oct-2026` | K | DIM_DATE | Date_Key = 2026-10-27 | Date du snapshot |

*Note d'état du 18/12/2026.* La mention « non implémentée » des correspondances géographiques DTM ci-dessus décrit l'état du 10/12/2026. Lors de la préparation (T-02, 11/12/2026), les codes DTM ont été rattachés à `adm2_pcode` par identité exacte de `adm2_srcid` (185/185 et 84/84) dans `dtm_restricted/FACT_DISPLACEMENT.csv`. Ce fichier n'est pas chargé dans le PBIX versionné (5B-D04, S-06) et DIM_GEO_DTM n'a pas été créée.

## 2. OCHA HNO → FACT_HUMANITARIAN_NEEDS
Proposition ⚠ (Q-06 à Q-08). Le JIAF `Cluster PIN` et le caseload contiennent les mêmes PIN par cluster (vérifié ligne à ligne : 0 écart sur les 9 clusters). Le caseload ajoute la cible et la ventilation sexe/âge. On propose donc :
- **FACT_HUMANITARIAN_NEEDS** (grain : localité × groupe de population × cluster, avec le membre `INTERSECTORAL` issu de la feuille IC) ← source principale : **caseload** (feuilles visibles).
- ➕ **FACT_NEEDS_POPULATION_BASE** (grain : localité × groupe) ← `Total Population` du JIAF (dénominateur JIAF).
- ➕ **FACT_NEEDS_SEVERITY** (grain : localité × cluster ou intersectoriel) ← feuille `Cluster Severity` (ordinal, jamais sommé).
- Le JIAF `Cluster PIN` sert de **contrôle croisé** (les PIN doivent être égaux à ceux du caseload).

| Fichier / feuille | Colonne exacte | Rôle | Table cible | Colonne cible | Remarque |
|---|---|---|---|---|---|
| caseload / 9 feuilles cluster + IC | `Admin 2 P-Code` | K | → DIM_GEO_HNO | HNO_Admin2_PCode | 188 codes. Identifiant **propre au HNO**, pas un référentiel maître (D-01). Code source conservé. Correspondance cible : `adm2_srcid` (O-02). Écarts de nom avec le COD-AB : SD15031, SD15033. |
| idem | `Population Group` | K | → DIM_POPULATION_GROUP | PopGroup_Key | `IDPs`→JIAF_IDP, `Non-displaced`→JIAF_NONDISPLACED, `Returnees`→JIAF_RETURNEE, `Refugees`→JIAF_REFUGEE (D-02) |
| idem | (nom de la feuille) `EDU`, `FSL`, … , `IC` | K | → DIM_CLUSTER | Cluster_Key | IC → `INTERSECTORAL`. v1 : nom de feuille conservé dans `Cluster_Sheet` de FACT_HUMANITARIAN_NEEDS, sans dimension dédiée aux clusters JIAF (5B-D03, OPEN §7) |
| idem | `Cluster PiN` / `Inter Cluster PiN` | M | FACT_HUMANITARIAN_NEEDS | PIN | Non additif entre clusters |
| idem | `Cluster Target` / `Inter Cluster Target` / `Cluster Targetd` | M | FACT_HUMANITARIAN_NEEDS | Target | Planification |
| idem | `Boys`, `Girls`, `Women`, `Men`, `Elderly Women (60+)`, `Elderly Men (60+)` / `Elderly men (60+)` | M | FACT_HUMANITARIAN_NEEDS | Target_Boys … Target_ElderlyMen | Ventilation de la cible |
| idem | `People with disabilities` / `People with Disabilities` | M | FACT_HUMANITARIAN_NEEDS | Target_PwD | Sous-ensemble de la cible (absent de `SM`, donc vide pour ce cluster) |
| idem | `ID`, `Admin 1`, `Admin 1 P-Code`, `Admin 2` | C | — | — | Contrôle (ID = groupe + P-code) |
| caseload / `MPC` | `Cluster PiN` | ⚠ X | — | — | Reprend le PIN intersectoriel, **ne pas charger comme PIN MPC** (Q-07) ; `Cluster Target` reste utilisable |
| caseload / `MPC Working`, `HEA Working` | toutes | X | — | — | Feuilles masquées de travail |
| JIAF / `Cluster PIN` | `Total Population` | M | ➕ FACT_NEEDS_POPULATION_BASE | Population_JIAF | 47 704 781. **Jamais mélangé** avec 51,7 M |
| JIAF / `Cluster PIN` | PIN par cluster, `Final PiN with refugee` | C | — | — | Contrôle croisé avec le caseload |
| JIAF / `Cluster PIN` | `Preliminary PiN` | X ⚠ | — | — | Version intermédiaire (Q-08) |
| JIAF / `Cluster PIN` | `Severity` | X | — | — | Doublon de la sévérité finale de la feuille Severity |
| JIAF / `Cluster PIN` | `GBV`, `Mine Action`, `Child Protection` | X | — | — | Vides |
| JIAF / `Cluster Severity` | 9 sévérités sectorielles + `Final Severity` | M (ordinal) | ➕ FACT_NEEDS_SEVERITY | Severity_Score | Cluster `INTERSECTORAL` pour `Final Severity` |
| JIAF / `Cluster Severity` | `Mortality`, `Malnutrition`, `Epidemics`, `FSLA`, `HR/IHL Violation` | A ⚠ | ➕ FACT_NEEDS_SEVERITY ou exclu | Critical_Indicator_* | Q-09 |
| JIAF / `Cluster Severity` | `GBV`, `Mine Action`, `General Protection` (0) ; 36 `Unnamed` | X | — | — | |
| JIAF / `PiN Historical Trend` | toutes | X ⚠ | — | — | Libellés ambigus, `CP New` = RCF (Q-10) |
| `sdn_hpc_needs_api_2026.csv` | `Population`, `In Need`, `Targeted` | M | ➕ FACT_NEEDS_NATIONAL (ou mesures de référence) | Population_HNO_National, PIN_National, Target_National | Niveau national uniquement (Q-06) |
| idem | `Affected`, `Reached`, `Info`, `Category` | X | — | — | Vides |

*Note d'état du 18/12/2026.* La correspondance cible `adm2_srcid` du HNO est appliquée depuis la préparation (T-03 : 188/188) : FACT_HUMANITARIAN_NEEDS porte `adm2_pcode`, relié à DIM_GEOGRAPHY dans le PBIX depuis v1.2 (STAR_SCHEMA_DESIGN §10.3). DIM_GEO_HNO n'a pas été créée ; les codes et noms sources restent dans `HNO_Admin2_SrcCode`, `HNO_Admin2_Name`, `HNO_Admin1_SrcCode` et `HNO_Admin1_Name`.

## 3. IPC → FACT_FOOD_SECURITY
**Décision D-05 (v0.2)** : FACT_FOOD_SECURITY contient les niveaux `NATIONAL` (fichier national) et `LEVEL1` (fichier level1) ; FACT_FOOD_SECURITY_AREA contient le fichier par zone, **isolé et sans rattachement géographique**. Rappel v0.1 : chaque mesure filtre **un seul** niveau, car la somme des zones ≠ le total national (phases 1-5) pour 7 des 8 cycles (tous sauf janv. 2026). Phase en ➕ **DIM_IPC_PHASE**.

| Fichier | Colonne exacte | Rôle | Table cible | Colonne cible | Remarque |
|---|---|---|---|---|---|
| 3 fichiers | `Date of analysis` | K | → DIM_ANALYSIS_SCENARIO | Analysis_Cycle | `Jan 2026` → clé de cycle |
| 3 fichiers | `Validity period` | K | → DIM_ANALYSIS_SCENARIO | Validity_Type | current = observation ; projections signalées |
| 3 fichiers | `From`, `To` | K/A | → DIM_DATE (via From) + DIM_ANALYSIS_SCENARIO | Period_Start_Date_Key, Period_End | Pas de relation de plage |
| 3 fichiers | `Phase` | K | → ➕ DIM_IPC_PHASE | Phase_Key | `all`, `1`..`5`, `3+` |
| 3 fichiers | `Number` | M | FACT_FOOD_SECURITY (national, level1) / FACT_FOOD_SECURITY_AREA (zone) | People | Conditionnel (voir STAR §7) |
| 3 fichiers | `Percentage` | X | — | — | Ne pas importer ; recalcul en DAX |
| 3 fichiers | `Total country population` | A | DIM_ANALYSIS_SCENARIO | Country_Pop_IPC | Attribut du cycle, jamais une mesure sommée |
| 3 fichiers | `Country` | X | — | — | Constant |
| level1 | `Level 1` | K | → DIM_IPC_LEVEL1 | IPC_Level1_Name | Pas de P-code. Libellés conservés tels que publiés (22). Correspondance avec un admin1 : **reportée** (dépend du COD-AB et d'une validation humaine) |
| area | `Level 1` | A | → DIM_IPC_AREA | IPC_Level1_Name | Attribut de la zone, pas de lien |
| area | `Area` | K | → DIM_IPC_AREA | IPC_Area_Name | **Aucun rattachement géographique en v1** (D-05) |
| level1 | lignes doubles par État (janv. 2026) | ⚠ | FACT_FOOD_SECURITY (LEVEL1) | — | Conserver toutes les lignes, ne pas dédupliquer (Q-15) |

## 4. FTS → FACT_FUNDING
Proposition (Q-16) : deux grains, qu'on ne peut pas mélanger. Choix du fichier de clusters (Q-17) : tranché par O-15, option C (fichier pays seul, plan 1514).
- **FACT_FUNDING** (grain : plan × cluster × année, plus les lignes hors plan) : besoins et financement agrégés.
- ➕ **FACT_FUNDING_FLOWS** (grain : flux FTS) : transactions par bailleur.

| Fichier | Colonne exacte | Rôle | Table cible | Colonne cible | Remarque |
|---|---|---|---|---|---|
| requirements | `id`, `code`, `name`, `typeId`, `typeName`, `startDate`, `endDate` | K/A | DIM_PLAN | Plan_Id, Plan_Code, Plan_Name, Plan_Type, Start, End | + membre `OFF_PLAN` (Not specified) |
| requirements | `year` | K | FACT_FUNDING → DIM_DATE | Year_Date_Key (01/01/année) | |
| requirements | `requirements` | M | FACT_FUNDING | Requirements_USD | Niveau plan |
| requirements | `funding` | M | FACT_FUNDING | Funding_USD | Niveau = `PLAN_TOTAL` ou `OFF_PLAN` |
| requirements | `percentFunded` | X | — | — | Recalcul DAX |
| requirements | `countryCode` | X | — | — | Constant |
| cluster (fichier pays, O-15 option C) | `clusterCode`, `cluster` | K | → DIM_CLUSTER | FTS_Cluster_Code | Fichier pays seul pour la ventilation de FACT_FUNDING en v1. Lignes `id` = 1514 uniquement (14 lignes) ; ce filtrage sera tracé dans TRANSFORMATION_LOG lors d'une future implémentation. Le fichier `globalcluster` n'est pas utilisé pour FACT_FUNDING en v1 ; les flux gardent leur classification globale (`destGlobalClusters`). v1 : aucune relation DIM_CLUSTER → FACT_FUNDING ; code et libellé de cluster conservés comme attributs du fait (STAR §4.2 et §5.1) |
| cluster (fichier pays) | `requirements`, `funding` | M | FACT_FUNDING | Requirements_USD, Funding_USD | Niveau = `PLAN_CLUSTER`. Plan 1514 : `funding` total 1 470 465 928 USD sur 14 lignes, dont « Not specified » 130 504 834 et « Multiple clusters/sectors (shared) » 21 431 970, inclus dans le total (contrôle O-16-CTRL-01). **Le total ne réconcilie pas** avec PLAN_TOTAL (écart de 7 315 318 USD, O-16 option A2 ; aucune correction) |
| cluster (fichier pays) | `percentFunded` | X | — | — | |
| incoming | `id` | K | ➕ FACT_FUNDING_FLOWS | Flow_Id | Unique |
| incoming | `date` | K | → DIM_DATE | Flow_Date_Key | |
| incoming | `amountUSD` | M | ➕ FACT_FUNDING_FLOWS | Amount_USD | |
| incoming | `status`, `flowType`, `contributionType`, `method`, `onBoundary` | A | ➕ FACT_FUNDING_FLOWS (dimensions dégénérées) | | Filtres obligatoires dans les mesures. Règle provisoire 5B-D06 (OPEN §7) : `Parked` et `Pass through` exclus des indicateurs principaux de flux, conservés dans les données ; `Carryover` reste dans les flux engagés provisoires, identifié distinctement ; O-18 ouvert |
| incoming | `srcOrganization`, `srcOrganizationTypes`, `srcLocations` | K/A | → DIM_DONOR | Donor_Name, Donor_Type, Donor_Country | Un type multi-valeur (Q-19) |
| incoming | `destPlanId` (vide = hors plan) | K | → DIM_PLAN | Plan_Key | Vide → `OFF_PLAN` |
| incoming | `destGlobalClusters` | K ⚠ | → DIM_CLUSTER | Cluster_Key | 21 flux multi-clusters (Q-20) |
| incoming | `destOrganization`, `destOrganizationTypes` | A ⚠ | ➕ DIM_ORGANIZATION (recipient) ou attribut | | Q-21 |
| incoming | `destLocations` | A | FACT_FUNDING_FLOWS | Dest_Countries | Pas de géographie infranationale dans FTS |
| incoming | `budgetYear`, `destUsageYearStart/End`, `srcUsageYear*`, `decisionDate`, `firstReportedDate`, `createdAt`, `updatedAt` | A | FACT_FUNDING_FLOWS | | |
| incoming | `description`, `keywords`, `refCode`, `destEmergency` | A | FACT_FUNDING_FLOWS (texte) | | `refCode` contient des tabulations |
| incoming | `originalAmount`, `originalCurrency`, `exchangeRate` | A | FACT_FUNDING_FLOWS | | Jamais sommé |
| incoming | `destPlan`, `destPlanCode`, `boundary`, `destProject`, `destProjectCode` | X | — | — | Redondant, constant ou vide |

## 5. Dimensions — origine des membres
| Dimension | Source(s) des membres | Clé proposée | Notes |
|---|---|---|---|
| DIM_DATE | Générée (calendrier). Bornes : 2000-01-01 → 2029-12-31 | Date (jour) | Colonnes Année, Mois, Trimestre ; marquée table de dates. Non nécessaire en v1 (5B-D02, OPEN §7) : les relations temporelles des l.41, 100 et 109 sont en attente |
| DIM_GEOGRAPHY (cible) | COD-AB OCHA, **collecté et vérifié le 10/12/2026** (`06_REFERENCE_RAW/COD_AB_SDN/`) | `adm2_pcode` | Correspondance par `adm2_srcid` / `adm1_srcid` (O-02) ; XAB et XHT exclus ; cible non implémentée. Le JIAF n'est pas le référentiel maître |
| DIM_GEO_DTM (intérim) | Feuilles ADMIN2 DTM (185 localités) | DTM_Admin2_PCode | Identifiants propres à la DTM |
| DIM_GEO_HNO (intérim) | JIAF / caseload (188 localités) | HNO_Admin2_PCode | Identifiants propres au HNO |
| DIM_CLUSTER | Feuilles caseload, en-têtes JIAF, `cluster`/`globalcluster` FTS | Cluster_Key | Un membre par libellé **et par système source**. Correspondance : §6 (D-07). v1 : aucune relation avec FACT_FUNDING ; usages distingués dans STAR §4.2 ; clé et cardinalité à fixer (AG2-009) |
| DIM_POPULATION_GROUP | DTM_IDP, DTM_RETURNEE, JIAF_IDP, JIAF_RETURNEE, JIAF_NONDISPLACED, JIAF_REFUGEE | PopGroup_Key | Membres séparés par source (D-02). Aucun regroupement inter-sources utilisé dans les mesures |
| DIM_SOURCE | RAW_FILES_MANIFEST.csv (11 fichiers) | Source_File_Key | Licence, SHA-256, date de modification, citation. Table de référence déconnectée en v1, sans relation avec les faits (5B-D01, OPEN §7) |
| DIM_ANALYSIS_SCENARIO | IPC (`Date of analysis` × `Validity period`, 21 combinaisons) + membres génériques `OBSERVED_SNAPSHOT` (DTM), `PLANNING_2026` (HNO), `REPORTED_FUNDING` (FTS) | Scenario_Key | Is_Projection (vrai/faux) |
| DIM_PLAN | FTS requirements (29 plans) + `OFF_PLAN` | Plan_Key | 2007 et 2014 ont 2 plans chacun |
| DIM_DONOR | FTS incoming `srcOrganization` (107) | Donor_Key | Liée seulement à FACT_FUNDING_FLOWS |
| ➕ DIM_IPC_PHASE | `all`, `1`..`5`, `3+` | Phase_Key | Is_Additive_Phase (1..5 = vrai) |
| DIM_IPC_LEVEL1 | 22 libellés `Level 1` (fichier level1) | IPC_Level1_Key | Pas de colonne P-code en v1 |
| DIM_IPC_AREA | 411 zones IPC | IPC_Area_Key | **Pas de colonne P-code en v1** (D-05) |

*Note d'état du 18/12/2026.* Ce tableau décrit les dimensions de conception. Le PBIX v1.7 ne contient que DIM_GEOGRAPHY (COD-AB, clé `adm2_pcode`, 188 lignes ; la mention « cible non implémentée » date du 10/12/2026), DIM_PLAN (30 lignes), DIM_SOURCE (13 fichiers, sans relation) et DIM_ANALYSIS_SCENARIO (21 scénarios IPC ; les membres génériques `OBSERVED_SNAPSHOT`, `PLANNING_2026` et `REPORTED_FUNDING` n'ont pas été créés). Les autres dimensions du tableau n'ont pas été créées (STAR_SCHEMA_DESIGN §10.1).

---
## 6. Correspondance des clusters JIAF ↔ FTS (D-07) — v0.2
Périmètre : **HNRP 2026 uniquement** (plan FTS 1514). Les codes de clusters « pays » du FTS sont propres à chaque plan et ne sont jamais réutilisés d'une année à l'autre. Cette table ne vaut donc pas pour les années antérieures.

Critères de classement :
- **VALIDÉE** : même secteur sans ambiguïté. Libellé identique, ou variante orthographique ou acronyme standard IASC, dans le même plan 2026. Pour le lien FTS pays ↔ FTS global, s'y ajoute l'égalité constatée des besoins **et** du financement 2026 entre les deux fichiers FTS. → **Utilisable automatiquement** dans les mesures.
- **PROBABLE** : équivalence soutenue par un indice (montants identiques, logique de périmètre), mais le périmètre ou le libellé n'est pas confirmé par une documentation. → **Non utilisée automatiquement.** Affichage possible seulement avec la mention « correspondance probable », après votre accord.
- **NON RÉSOLUE** : pas d'équivalent, périmètre inconnu, ou colonne source vide. → **Jamais utilisée.**

### 6.1 JIAF / caseload ↔ FTS pays (plan 1514)
| # | JIAF (colonne `Cluster PIN`) / feuille caseload | FTS pays (`cluster`, `clusterCode`) | Statut | Justification |
|---|---|---|---|---|
| C-01 | `Education` / `EDU` | Education (8800) | **VALIDÉE** | Libellé identique, même plan |
| C-02 | `Food Security and Livlihoods` / `FSL` | Food Security and Livelihoods (8804) | **VALIDÉE** | Libellé identique à une faute de frappe près (« Livlihoods ») |
| C-03 | `Health ` / `HEA` | Health (8805) | **VALIDÉE** | Libellé identique (espace final dans le JIAF) |
| C-04 | `Nutrition` / `NUT` | Nutrition (8806) | **VALIDÉE** | Libellé identique |
| C-05 | `WASH` / `WSH` | Water, Sanitation and Hygiene (8809) | **VALIDÉE** | WASH est l'acronyme standard de ce secteur |
| C-06 | `Shelter NFI ` / `NFI` | Emergency Shelter and Non-Food Items (8802) | **VALIDÉE** | Intitulé standard du cluster Abris / articles non alimentaires |
| C-07 | `Site Management ` / `SM` | Site Management (8615) | **VALIDÉE** | Libellé identique |
| C-08 | (pas de colonne JIAF) / `MPC` | Multi-Purpose Cash (8799) | **VALIDÉE** pour la **cible** uniquement | Acronyme standard. ⚠ Le `Cluster PiN` de la feuille MPC reproduit le PIN intersectoriel : il n'est pas utilisable (Q-07) |
| C-09 | `Protection` / `PRO` | Protection (8803) | **PROBABLE** | Libellé identique, mais **périmètre incertain** : le FTS pays « Protection » regroupe 4 lignes globales (protection générale, protection de l'enfance, VBG, lutte antimines ; 239 732 523 USD), alors que le JIAF a des colonnes GBV, Mine Action et Child Protection vides. On ne sait pas si le PIN Protection du JIAF couvre ces domaines |
| C-10 | `RCF` / `RCF` | Refugee Response (8808) | **PROBABLE** | Le PIN RCF ne concerne que le groupe Refugees, ce qui est cohérent avec une réponse aux réfugiés. Mais le sigle RCF n'est défini dans aucun fichier collecté |
| C-11 | `Final PiN with refugee` / `IC` (INTERSECTORAL) | — | **NON RÉSOLUE** (sans équivalent) | Le FTS n'a pas de cluster « intersectoriel ». Le financement total du plan relève de DIM_PLAN, pas d'un cluster |
| C-12 | `GBV`, `Mine Action`, `Child Protection` (colonnes vides) | — (pas de cluster pays distinct) | **NON RÉSOLUE** | Colonnes JIAF vides (752/752) |
| C-13 | — | Coordination, Thematic and System Support (8801) | **NON RÉSOLUE** (financement seul) | Pas de PIN associé |
| C-14 | — | Enabling Services (8807) | **NON RÉSOLUE** (financement seul) | Pas de PIN associé |
| C-15 | — | Not specified ; Multiple clusters/sectors (shared) | **NON RÉSOLUE** | Pas de cluster identifiable |

### 6.2 FTS pays ↔ FTS global (plan 1514) — utile pour relier FACT_FUNDING_FLOWS (clusters globaux) aux clusters du plan. **Non utilisée dans les analyses v1 (O-15, option C)** ; conservée pour une évolution ultérieure
Montants 2026 vérifiés le 10/12/2026 : pour chaque paire, les **besoins et le financement** sont identiques entre les deux fichiers FTS. Pour G-12 (Protection), la somme des 4 lignes globales égale la ligne pays, en besoins (239 732 523 USD) comme en financement (106 937 705 USD).
| # | FTS pays (code) | FTS global (code) | Besoins 2026 identiques | Statut | Justification |
|---|---|---|---|---|---|
| G-01 | Education (8800) | Education (3) | 64 265 899 | **VALIDÉE** | Même libellé et mêmes montants |
| G-02 | Food Security and Livelihoods (8804) | Food Security (6) | 644 926 999 | **VALIDÉE** | Équivalence standard et mêmes montants |
| G-03 | Health (8805) | Health (7) | 325 279 943 | **VALIDÉE** | Idem |
| G-04 | Nutrition (8806) | Nutrition (9) | 310 315 328 | **VALIDÉE** | Idem |
| G-05 | Water, Sanitation and Hygiene (8809) | Water Sanitation Hygiene (11) | 375 934 574 | **VALIDÉE** | Idem |
| G-06 | Emergency Shelter and Non-Food Items (8802) | Emergency Shelter and NFI (4) | 179 371 251 | **VALIDÉE** | Idem |
| G-07 | Multi-Purpose Cash (8799) | Multipurpose Cash (16) | 121 347 117 | **VALIDÉE** | Idem |
| G-08 | Site Management (8615) | Camp Coordination / Management (1) | 14 990 359 | **VALIDÉE** | Équivalence standard (CCCM) et mêmes montants |
| G-09 | Coordination, Thematic and System Support (8801) | Coordination and support services (26480) | 18 819 730 | **VALIDÉE** | Libellés proches et mêmes montants |
| G-10 | Enabling Services (8807) | Logistics (8) | 44 550 549 | **PROBABLE** | Mêmes montants, mais « Enabling Services » peut couvrir plus que la logistique |
| G-11 | Refugee Response (8808) | Multi-sector (26479) | 526 694 321 | **PROBABLE** | Mêmes montants pour 2026. « Multi-sector » désigne d'autres réalités selon les années et dans les flux (122 flux « Multi-sector ») |
| G-12 | Protection (8803) | Protection (10) + Child Protection (12) + GBV (13) + Mine Action (15) | 239 732 523 = 59 437 960 + 68 065 881 + 93 343 008 + 18 885 674 | **VALIDÉE** (relation 1 → 4) | Somme exacte des besoins. Correspondance de regroupement, pas d'équivalence 1:1 |
| G-13 | — | Agriculture (26512), Other (26481) | besoins vides | **NON RÉSOLUE** | Financement sans cluster pays correspondant |
| G-14 | — | Early Recovery (flux seulement) | — | **NON RÉSOLUE** | Apparaît seulement dans un flux multi-clusters |

### 6.3 Règle d'usage
- Les mesures qui croisent besoins et financement n'utilisent que les lignes **VALIDÉE** de 6.1, et pour les flux, de 6.2. En v1, aucun croisement entre les flux (clusters globaux) et les clusters pays n'est autorisé (O-15) : la partie de cette règle relative à 6.2 est sans usage.
- Les clusters C-09 (Protection) et C-10 (RCF) n'apparaissent pas dans les comparaisons automatiques tant que vous ne les avez pas validés explicitement.
- Les 21 flux multi-clusters (`destGlobalClusters` contenant une virgule) ne sont rattachés à **aucun** cluster dans les comparaisons. Ils sont affectés au membre « MULTIPLE ».

---
## 7. Libellés français d'affichage (mission 6A, 13/12/2026)
Section ajoutée par la mission 6A-D. Elle relie les valeurs sources, les clés techniques préparées, les tables de `07_REFERENCE_LABELS_FR/` et les colonnes françaises ajoutées aux CSV préparés. Les libellés sont dérivés (rôle **A**, attribut d'affichage) et rattachés par égalité exacte de code ; ils ne créent **aucune** correspondance nouvelle et ne modifient aucun statut des §1 à §6. Détail des colonnes : DATA_DICTIONARY §8 ; exécution : TRANSFORMATION_LOG §7 (T-08).

### 7.1 Chaîne de correspondance
| Fichier source / colonne | Clé technique préparée (inchangée) | Table de référence (rattachement) | Colonne ajoutée | Rôle | Contrôle de concordance |
|---|---|---|---|---|---|
| COD-AB `sdn_admin1` / `adm1_pcode`, `adm1_name` | DIM_GEOGRAPHY[`adm1_pcode`] | `LABELS_FR_STATES.csv` (`code_source` = `adm1_pcode`) | DIM_GEOGRAPHY[`adm1_name_fr`] | A | `adm1_name` = `valeur_source` (18/18) |
| Caseload HNO / `Population Group` | FACT_HUMANITARIAN_NEEDS[`PopGroup_Key`] (correspondance existante : `IDPs`→JIAF_IDP, `Non-displaced`→JIAF_NONDISPLACED, `Returnees`→JIAF_RETURNEE, `Refugees`→JIAF_REFUGEE) | `LABELS_FR_POPULATION_GROUPS.csv` (`code_source` = `PopGroup_Key`) | FACT_HUMANITARIAN_NEEDS[`Population_Group_FR`] | A | `Population_Group_Source` = `valeur_source` |
| Caseload HNO / nom de feuille (`EDU`… `IC`) | FACT_HUMANITARIAN_NEEDS[`Cluster_Sheet`] | `LABELS_FR_CLUSTER_SHEETS.csv` (`code_source` = `Cluster_Sheet`) | FACT_HUMANITARIAN_NEEDS[`Cluster_Label_FR`] | A | En-tête JIAF (`Cluster PIN`) = `valeur_source` ; MPC sans en-tête |
| FTS `fts_requirements_funding_cluster_sdn.csv` (plan 1514) / `cluster`, `clusterCode` | FACT_FUNDING[`FTS_Country_Cluster_Name`], [`FTS_Country_Cluster_Code`] (lignes `PLAN_CLUSTER`) | `LABELS_FR_FTS_COUNTRY_CLUSTERS.csv` (`code_source` = nom du cluster) | FACT_FUNDING[`FTS_Country_Cluster_Name_FR`] | A | `FTS_Country_Cluster_Code` = `code_associe` (14/14 ; vide pour « Not specified » et « Multiple clusters/sectors (shared) ») |
| IPC / `Date of analysis` | DIM_ANALYSIS_SCENARIO[`Analysis_Cycle`] | `LABELS_FR_IPC_CYCLES.csv` (`code_source` = `Analysis_Cycle`) | DIM_ANALYSIS_SCENARIO[`Cycle_Label_FR`], [`Cycle_Sort`] | A, tri | `Cycle_Sort` = AAAAMM de `Analysis_Cycle` (8/8) |
| IPC / `Validity period` | DIM_ANALYSIS_SCENARIO[`Validity_Type`] | `LABELS_FR_IPC_VALIDITY.csv` (`code_source` = `Validity_Type`) | DIM_ANALYSIS_SCENARIO[`Validity_Label_FR`], [`Validity_Sort`] | A, tri | 3/3 valeurs couvertes |
| Dérivée des deux lignes précédentes | DIM_ANALYSIS_SCENARIO[`Scenario_Key`] | `LABELS_FR_IPC_CYCLES.csv` et `LABELS_FR_IPC_VALIDITY.csv` | DIM_ANALYSIS_SCENARIO[`Scenario_Label_FR`], [`Scenario_Sort`] | A, tri | 21 libellés et 21 clés uniques, ordre chronologique |
| IPC / `Phase` (3 fichiers) | FACT_FOOD_SECURITY_NATIONAL, _LEVEL1, _AREA[`Phase`] | `LABELS_FR_IPC_PHASES.csv` (`code_source` = `Phase`) | [`Phase_Label_FR`], [`Phase_Sort`] dans les 3 faits | A, tri | 7/7 valeurs couvertes dans chaque fait |

Règle bloquante : une valeur source sans libellé validé n'est ni traduite ni rapprochée ; elle reste sans libellé et fait échouer le contrôle (`CONTROL_RESULTS.json`). Aucun rattachement par le nom ni approximatif.

### 7.2 Nomenclature JIAF (besoins) — `Cluster_Label_FR`
| `Cluster_Sheet` | En-tête JIAF | Libellé français | Statut du libellé | Correspondance JIAF ↔ FTS (§6.1, inchangée) |
|---|---|---|---|---|
| `IC` | Final PiN with refugee | Intersectoriel | Validé | C-11 **NON RÉSOLUE** |
| `EDU` | Education | Éducation | Validé | C-01 **VALIDÉE** |
| `FSL` | Food Security and Livlihoods | Sécurité alimentaire et moyens d'existence | Validé | C-02 **VALIDÉE** |
| `HEA` | Health | Santé | Validé | C-03 **VALIDÉE** |
| `NUT` | Nutrition | Nutrition | Validé | C-04 **VALIDÉE** |
| `PRO` | Protection | Protection | Validé | C-09 **PROBABLE** |
| `NFI` | Shelter NFI | Abris et articles non alimentaires | Validé | C-06 **VALIDÉE** |
| `WSH` | WASH | Eau, assainissement et hygiène | Validé | C-05 **VALIDÉE** |
| `SM` | Site Management | Gestion des sites | Validé | C-07 **VALIDÉE** |
| `MPC` | — (pas de colonne JIAF) | Transferts monétaires à usages multiples | Validé | C-08 **VALIDÉE pour la cible uniquement** |
| `RCF` | RCF | RCF | Validé | C-10 **PROBABLE** |

### 7.3 Nomenclature FTS pays, plan 1514 (financements) — `FTS_Country_Cluster_Name_FR`
| `FTS_Country_Cluster_Name` | Code | Libellé français | Statut du libellé | §6.1 (JIAF ↔ FTS) | §6.2 (FTS pays ↔ global) |
|---|---|---|---|---|---|
| Coordination, Thematic and System Support | 8801 | Coordination, appui thématique et appui au système | Validé — traduction de travail | C-13 **NON RÉSOLUE** | G-09 **VALIDÉE** |
| Education | 8800 | Éducation | Validé | C-01 **VALIDÉE** | G-01 **VALIDÉE** |
| Emergency Shelter and Non-Food Items | 8802 | Abris d'urgence et articles non alimentaires | Validé | C-06 **VALIDÉE** | G-06 **VALIDÉE** |
| Enabling Services | 8807 | Services d'appui | Validé — traduction de travail | C-14 **NON RÉSOLUE** | G-10 **PROBABLE** |
| Food Security and Livelihoods | 8804 | Sécurité alimentaire et moyens d'existence | Validé | C-02 **VALIDÉE** | G-02 **VALIDÉE** |
| Health | 8805 | Santé | Validé | C-03 **VALIDÉE** | G-03 **VALIDÉE** |
| Multi-Purpose Cash | 8799 | Transferts monétaires à usages multiples | Validé | C-08 **VALIDÉE (cible)** | G-07 **VALIDÉE** |
| Nutrition | 8806 | Nutrition | Validé | C-04 **VALIDÉE** | G-04 **VALIDÉE** |
| Protection | 8803 | Protection | Validé | C-09 **PROBABLE** | G-12 **VALIDÉE (1 → 4)** |
| Refugee Response | 8808 | Réponse aux réfugiés | Validé | C-10 **PROBABLE** | G-11 **PROBABLE** |
| Site Management | 8615 | Gestion des sites | Validé | C-07 **VALIDÉE** | G-08 **VALIDÉE** |
| Water, Sanitation and Hygiene | 8809 | Eau, assainissement et hygiène | Validé | C-05 **VALIDÉE** | G-05 **VALIDÉE** |
| Not specified | — | Non précisé | Validé | C-15 **NON RÉSOLUE** | — |
| Multiple clusters/sectors (shared) | — | Plusieurs clusters/secteurs (partagé) | Validé | C-15 **NON RÉSOLUE** | — |

### 7.4 Règles d'usage des libellés
- Les libellés JIAF et FTS restent dans des colonnes et des tables séparées. Un même mot français (« Éducation », « Gestion des sites »…) n'établit aucune équivalence : seules comptent les correspondances et statuts du §6.
- Les statuts **PROBABLE** sont conservés : C-09 (Protection, périmètre), C-10 (RCF ↔ Refugee Response), G-10 (Enabling Services ↔ Logistics), G-11 (Refugee Response ↔ Multi-sector). « RCF » reste affiché en sigle, non développé et non fusionné avec « Réponse aux réfugiés » ; « Services d'appui » n'est pas remplacé par « Logistique ».
- Les correspondances **NON RÉSOLUE** (C-11 à C-15, G-13, G-14) sont inchangées. « Non précisé » et « Plusieurs clusters/secteurs (partagé) » restent affichées séparément (C-15).
- Questions ouvertes inchangées : S-05 (sigle RCF, périmètre Protection), O-13, O-17, AG2-009.
- Traductions de travail (non officielles) : « Population non déplacée », « Coordination, appui thématique et appui au système », « Services d'appui » (DATA_DICTIONARY §8.5).

## 8. Géométries ADM1 COD-AB → carte des 18 États (PBIX v1.7, 18/12/2026)
Section ajoutée par la mission documentaire post-v1.7. Les géométries ne sont pas chargées dans le modèle : elles sont incorporées au rapport comme ressource cartographique. Aucune table cible, aucune clé et aucune valeur préparée n'est créée ou modifiée ; DIM_SOURCE n'est pas modifiée (13 fichiers). La ressource dérivée n'est pas un jeu de données humanitaires. Dérivation : TRANSFORMATION_LOG §8 (T-09) ; description du fichier : DATA_DICTIONARY §9 ; fonctionnement de la carte : STAR_SCHEMA_DESIGN §12.

### 8.1 Correspondance des champs
Source : `06_REFERENCE_RAW/COD_AB_SDN/sdn_admin_boundaries.geojson.zip`, couche `sdn_admin1.geojson`. Ressource dérivée : `06_POWER_BI/ASSETS/SDN_ADM1_18_STATES_TOPOJSON.json`.

| Champ ou élément source | Élément de la ressource dérivée | Usage dans le rapport | Rôle |
|---|---|---|---|
| `adm0_pcode` | `properties.adm0_pcode` (`SDN` seulement) | Sélection : `adm0_pcode` = 'SDN' et `adm1_pcode` de `SDN.001` à `SDN.018` | C |
| `adm1_pcode` | `id` et `properties.adm1_pcode` | Clé de la carte, appariée à DIM_GEOGRAPHY[`adm1_pcode`] par identité exacte (18/18) | K |
| `geometry` (MultiPolygon) | `arcs` | Contours des États : sommets inchangés, sens de parcours inversé (horaire) pour la carte de formes | A |
| `adm1_name`, `adm1_name1` | `properties.adm1_name`, `properties.adm1_name1` | Traçabilité ; non affichés | A |
| `adm0_name`, `version`, `valid_from` | Propriétés du même nom | Traçabilité | A |
| `adm1_name2`, `adm1_name3`, `adm1_type`, `adm1_srcid`, `adm0_name1` à `adm0_name3`, `adm0_type`, `adm0_srcid`, `updated`, `valid_to`, `lang` à `lang3`, `area_sqkm`, `level` | Non repris | — | X |
| Entités `XAB` (Abyei) et `XHT` (Hala'ib) | Non reprises | Non représentées (O-02, point 6) | X |

### 8.2 Correspondance des valeurs affichées
- Localisation : DIM_GEOGRAPHY[`adm1_pcode`] ↔ `id` des géométries.
- Libellé : DIM_GEOGRAPHY[`adm1_name_fr`], issu de `LABELS_FR_STATES.csv` par `adm1_pcode` (§7.1). Les noms COD-AB de la ressource ne sont pas affichés.
- Valeur : mesure `PIN Intersectoral` sur FACT_HUMANITARIAN_NEEDS (feuille `IC`, §2), filtrée par la relation existante DIM_GEOGRAPHY[`adm2_pcode`] → FACT_HUMANITARIAN_NEEDS[`adm2_pcode`]. La carte n'utilise ni les PiN des clusters ni aucune donnée DTM.
