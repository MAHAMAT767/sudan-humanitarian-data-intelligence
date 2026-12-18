# DAX_MEASURES_PROPOSAL — mesures proposées (non exécutées)
Version **0.2** — 10 décembre 2026 (décisions D-01 à D-07, voir STAR_SCHEMA_DESIGN §0). Ces mesures sont des **propositions de définitions**. Avertissement (11/12/2026) : les décisions 5B-D01 à 5B-D06 (OPEN_QUESTIONS_AND_RISKS §7) rendent non conformes, en l'état, les mesures suivantes, à réviser dans une mission distincte : §01 l.18-69 (mesures DTM, non alimentées dans le PBIX versionné, qui ne contient aucune donnée DTM : 5B-D04) ; §02 l.75-110 et §04 l.240-251 (sélection des clusters JIAF par DIM_CLUSTER, alors que `Cluster_Sheet` reste dans FACT_HUMANITARIAN_NEEDS : 5B-D03 ; croisements toujours soumis à D-07) ; §04 l.205-216 (aucune exclusion des flux `Parked` et `Pass through` ; `Carryover` à conserver dans les flux engagés provisoires : 5B-D06 ; colonne `Amount_USD` inexistante, colonne réelle `amountUSD`) ; §99 l.260-262 (`SELECTEDVALUE` sur DIM_SOURCE, table de référence déconnectée, renvoie une valeur vide sans sélection : 5B-D01) ; §04 l.218 (commentaire « ou issue de DIM_SOURCE[HDX_Last_Modified] » : DIM_SOURCE étant déconnectée, cette valeur ne filtre pas automatiquement les faits et n'est pas filtrée par eux ; la lire exigerait de cibler explicitement le fichier FTS : 5B-D01). Aucune relation DIM_CLUSTER → FACT_FUNDING en v1 (STAR §5.1 ; OPEN §4 point 6) : `% Funded (Cluster)` (§04 l.228-230) et `Funding USD for JIAF Cluster (validated mapping only)` (§04 l.239-251) supposent qu'un filtre sur DIM_CLUSTER atteigne FACT_FUNDING ; elles sont **non implémentables en l'état** dans le modèle v1 et conservées comme propositions documentaires. **Statut global (12/12/2026, mission 5H) : cette proposition n'est pas une version prête à implémenter.** Une mission distincte de réécriture et de validation devra traiter, avant toute implémentation : (1) les mesures de cluster incompatibles avec les relations autorisées (§02 l.75-110 ; §04 l.228-230 et l.239-251) ; (2) la référence `FACT_FUNDING_FLOWS[Amount_USD]` (§04 l.206, 209 et 212), à vérifier par rapport à la colonne réelle `amountUSD` ; (3) les exclusions de flux de 5B-D06 (§04 l.205-216) ; (4) les mesures et commentaires qui lisent DIM_SOURCE sans propagation de filtre (§04 l.218 ; §99 l.260-262) ; (5) les mesures IPC, écrites pour une table `FACT_FOOD_SECURITY` unique et pour DIM_IPC_PHASE, non préparées, et sans traitement des lignes ambiguës de LEVEL1 (§03 l.128-182 ; 5B-D05) ; (6) les mesures qui exigent `Scenario_Key` dans les faits IPC (§03 l.132 et l.175 ; STAR_SCHEMA_DESIGN §10.4) ; (7) les mesures de financement sans garde-fou de plan ni de contexte (§04 l.185-203, l.222-226 et l.234-235 ; AG2-002a). La mesure `Flows Funded USD (Paid + Committed)` (§04 l.214) **n'est pas retenue pour les indicateurs principaux de la v1** : elle ne représente pas un montant reçu, les flux payés et engagés restant des indicateurs séparés ; elle n'est conservée qu'à titre exploratoire (OPEN_QUESTIONS_AND_RISKS §4 point 7). Cet avertissement ne modifie aucune mesure.

**Changements de la v0.2** :
- Clés de population DTM_* / JIAF_* (D-02).
- Dimensions géographiques propres à chaque source (D-01).
- IPC limité aux niveaux national et État, plus une table « zone » isolée (D-05).
- **Aucun % IPC en v1** (D-06).
- Croisements besoins ↔ financement seulement via les correspondances de clusters VALIDÉE (D-07).
- Les mesures qui reposent sur des tables encore « proposées » sont marquées ⏸.

 Aucune n'a été créée ni testée. Elles s'appuient sur les noms de tables et de colonnes **proposés** dans STAR_SCHEMA_DESIGN.md, à ajuster après validation.
Chaque indicateur dérivé (ratio, taux, part) est marqué 🔶 : **sa définition doit être validée avant usage**, conformément à la consigne « aucun indicateur calculé sans validation ».

Conventions : les mesures de base sont des SUM sur une seule colonne et un seul grain. Elles sont rangées dans des dossiers d'affichage (`01 Displacement`, `02 Needs`, `03 Food Security`, `04 Funding`, `99 Metadata`). Les colonnes de faits sont masquées : seules les mesures sont exposées.

---
## 01 — Déplacement (DTM)
```DAX
IDPs (DTM) :=
CALCULATE ( SUM ( FACT_DISPLACEMENT[Individuals] ),
            DIM_POPULATION_GROUP[PopGroup_Key] = "DTM_IDP" )

IDP Households (DTM) :=
CALCULATE ( SUM ( FACT_DISPLACEMENT[Households] ),
            DIM_POPULATION_GROUP[PopGroup_Key] = "DTM_IDP" )

Returnees (DTM) :=
CALCULATE ( SUM ( FACT_DISPLACEMENT[Individuals] ),
            DIM_POPULATION_GROUP[PopGroup_Key] = "DTM_RETURNEE" )

Returnee Households (DTM) :=
CALCULATE ( SUM ( FACT_DISPLACEMENT[Households] ),
            DIM_POPULATION_GROUP[PopGroup_Key] = "DTM_RETURNEE" )

Returnees from Abroad (DTM) :=
CALCULATE ( SUM ( FACT_DISPLACEMENT_ORIGIN[Individuals] ),
            DIM_POPULATION_GROUP[PopGroup_Key] = "DTM_RETURNEE",
            DIM_ORIGIN_DTM[Origin_Type] = "ABROAD" )

Returnees from Internal Displacement (DTM) :=
CALCULATE ( SUM ( FACT_DISPLACEMENT_ORIGIN[Individuals] ),
            DIM_POPULATION_GROUP[PopGroup_Key] = "DTM_RETURNEE",
            DIM_ORIGIN_DTM[Origin_Type] = "STATE" )

IDPs by State of Origin (DTM) :=      -- à utiliser avec DIM_ORIGIN_DTM en axe
CALCULATE ( SUM ( FACT_DISPLACEMENT_ORIGIN[Individuals] ),
            DIM_POPULATION_GROUP[PopGroup_Key] = "DTM_IDP" )

Non-Sudanese IDPs (DTM) := SUM ( FACT_DISPLACEMENT[Individuals_NonSudanese] )

DTM Snapshot Date := MAX ( FACT_DISPLACEMENT[Date_Key] )      -- affichage « au 27/10/2026 »
```
🔶 Indicateurs dérivés à valider :
```DAX
Share of National IDPs % :=          -- part d'une zone dans le total national DTM
DIVIDE ( [IDPs (DTM)],
         CALCULATE ( [IDPs (DTM)], REMOVEFILTERS ( DIM_GEO_DTM ) ) )

Avg Persons per IDP Household :=     -- moyenne indicative, non publiée par l'OIM
DIVIDE ( [IDPs (DTM)], [IDP Households (DTM)] )

Returnees from Abroad % :=
DIVIDE ( [Returnees from Abroad (DTM)], [Returnees (DTM)] )
```
⛔ **Ne pas créer** de mesure « Total displaced = IDPs + Returnees ». Ce sont deux populations distinctes, et un retourné n'est plus un déplacé.
⛔ **Aucune mesure combinant DTM_* et JIAF_*** (somme, écart, ratio, « taux de couverture DTM / JIAF ») : D-02.

---
## 02 — Besoins humanitaires (HNRP 2026)
```DAX
-- PIN intersectoriel : seul PIN additionnable entre clusters (cluster technique INTERSECTORAL)
PIN Intersectoral :=
CALCULATE ( SUM ( FACT_HUMANITARIAN_NEEDS[PIN] ),
            DIM_CLUSTER[Is_Intersectoral] = TRUE () )

Target Intersectoral :=
CALCULATE ( SUM ( FACT_HUMANITARIAN_NEEDS[Target] ),
            DIM_CLUSTER[Is_Intersectoral] = TRUE () )

-- PIN par cluster : renvoie BLANK si plusieurs clusters sont sélectionnés (évite la somme interdite)
PIN Cluster :=
IF ( HASONEVALUE ( DIM_CLUSTER[Cluster_Key] )
        && NOT SELECTEDVALUE ( DIM_CLUSTER[Is_Intersectoral] ),
     SUM ( FACT_HUMANITARIAN_NEEDS[PIN] ) )

Target Cluster :=
IF ( HASONEVALUE ( DIM_CLUSTER[Cluster_Key] )
        && NOT SELECTEDVALUE ( DIM_CLUSTER[Is_Intersectoral] ),
     SUM ( FACT_HUMANITARIAN_NEEDS[Target] ) )

Target Persons with Disabilities :=      -- sous-ensemble de la cible ; vide pour Site Management (SM)
IF ( HASONEVALUE ( DIM_CLUSTER[Cluster_Key] ),
     SUM ( FACT_HUMANITARIAN_NEEDS[Target_PwD] ) )

Population Reference (JIAF) := SUM ( FACT_NEEDS_POPULATION_BASE[Population_JIAF] )   -- ⏸ table proposée ; 47 704 781 au total

Population Reference (HNO National) := SUM ( FACT_NEEDS_NATIONAL[Population_HNO_National] )   -- ⏸ table proposée ; 51 700 000 ; jamais utilisé comme dénominateur de mesures infranationales

Severity Final (Max) :=      -- ⏸ table proposée ; ordinal : jamais SUM ni AVERAGE
CALCULATE ( MAX ( FACT_NEEDS_SEVERITY[Severity_Score] ),
            DIM_CLUSTER[Is_Intersectoral] = TRUE () )

Severity Cluster (Max) :=
IF ( HASONEVALUE ( DIM_CLUSTER[Cluster_Key] ),
     MAX ( FACT_NEEDS_SEVERITY[Severity_Score] ) )

Localities at Severity 4+ :=  -- décompte de localités, pas de personnes
CALCULATE ( DISTINCTCOUNT ( FACT_NEEDS_SEVERITY[Admin2_PCode] ),
            DIM_CLUSTER[Is_Intersectoral] = TRUE (),
            FACT_NEEDS_SEVERITY[Severity_Score] >= 4 )
```
🔶 Indicateurs dérivés à valider :
```DAX
Targeting Rate % :=            -- part du PIN ciblée (même source, même grain)
DIVIDE ( [Target Intersectoral], [PIN Intersectoral] )

PIN Rate (JIAF base) % :=      -- PIN / population JIAF ; jamais / 51,7 M
DIVIDE ( [PIN Intersectoral], [Population Reference (JIAF)] )
```
Contrôle (page de QA, non publiée) :
```DAX
Check PIN = National API :=    -- doit valoir 0
[PIN Intersectoral] - SUM ( FACT_NEEDS_NATIONAL[PIN_National] )
```

---
## 03 — Sécurité alimentaire (IPC) — v0.2
Périmètre v1 (D-05) : **FACT_FOOD_SECURITY** contient les niveaux NATIONAL et LEVEL1. **FACT_FOOD_SECURITY_AREA** contient les zones, sans lien géographique. Garde-fou : une mesure IPC renvoie BLANK sauf si **un seul scénario** (cycle × validité) et **un seul niveau** sont sélectionnés.
```DAX
IPC Context Is Valid :=
HASONEVALUE ( DIM_ANALYSIS_SCENARIO[Scenario_Key] )
    && HASONEVALUE ( FACT_FOOD_SECURITY[Reporting_Level] )

IPC People in Phase :=          -- à utiliser avec DIM_IPC_PHASE en axe
IF ( [IPC Context Is Valid] && HASONEVALUE ( DIM_IPC_PHASE[Phase_Key] ),
     SUM ( FACT_FOOD_SECURITY[People] ) )

IPC People Phase 3+ :=
IF ( [IPC Context Is Valid],
     CALCULATE ( SUM ( FACT_FOOD_SECURITY[People] ), DIM_IPC_PHASE[Phase_Label] = "3+" ) )

IPC People Phase 4 :=
IF ( [IPC Context Is Valid],
     CALCULATE ( SUM ( FACT_FOOD_SECURITY[People] ), DIM_IPC_PHASE[Phase_Label] = "4" ) )

IPC People Phase 5 :=
IF ( [IPC Context Is Valid],
     CALCULATE ( SUM ( FACT_FOOD_SECURITY[People] ), DIM_IPC_PHASE[Phase_Label] = "5" ) )

IPC Is Projection := SELECTEDVALUE ( DIM_ANALYSIS_SCENARIO[Is_Projection] )

IPC Scenario Label :=            -- obligatoire dans le titre de chaque visuel IPC
SELECTEDVALUE ( DIM_ANALYSIS_SCENARIO[Analysis_Cycle] ) & " – "
    & SELECTEDVALUE ( DIM_ANALYSIS_SCENARIO[Validity_Type] )
    & IF ( [IPC Is Projection], " (PROJECTION)", " (observation)" )

IPC Coverage Note := SELECTEDVALUE ( DIM_ANALYSIS_SCENARIO[Coverage_Note] )   -- par exemple « couverture partielle : ~8,3 M analysés »
```
Mesures de **contrôle qualité uniquement** (page de QA non publiée ; elles servent à **établir** la couverture, pas à la publier) :
```DAX
QA IPC Population Phase all (as published) :=
IF ( [IPC Context Is Valid],
     CALCULATE ( SUM ( FACT_FOOD_SECURITY[People] ), DIM_IPC_PHASE[Phase_Label] = "all" ) )

QA IPC Population Classified (Phases 1-5) :=
IF ( [IPC Context Is Valid],
     CALCULATE ( SUM ( FACT_FOOD_SECURITY[People] ), DIM_IPC_PHASE[Is_Additive_Phase] = TRUE () ) )

QA IPC Classified vs Published Gap := [QA IPC Population Phase all (as published)] - [QA IPC Population Classified (Phases 1-5)]
```
Zones (FACT_FOOD_SECURITY_AREA) : tableau de consultation uniquement, sans carte ni agrégation au niveau État ou national :
```DAX
IPC Area People in Phase :=
IF ( HASONEVALUE ( DIM_ANALYSIS_SCENARIO[Scenario_Key] )
        && HASONEVALUE ( DIM_IPC_AREA[IPC_Area_Key] )
        && HASONEVALUE ( DIM_IPC_PHASE[Phase_Key] ),
     SUM ( FACT_FOOD_SECURITY_AREA[People] ) )
```
⛔ **Non autorisés en v1 (D-06)** : tout pourcentage IPC (part de la population en phase 3+, avec quelque dénominateur que ce soit), toute variation entre cycles, toute somme à travers `Validity period` ou les niveaux. Les définitions v0.1 (« % of classified », « % of published 'all' ») sont **mises de côté**. Elles ne seront réexaminées que lorsque le dénominateur et la couverture auront été établis et validés pour chaque cycle et chaque niveau (dépendance O-03).

---
## 04 — Financement (FTS)
```DAX
Requirements USD (Plan) :=
CALCULATE ( SUM ( FACT_FUNDING[Requirements_USD] ),
            FACT_FUNDING[Funding_Level] = "PLAN_TOTAL" )

Funding USD (Plan, FTS plan total) :=           -- 1 463 150 610 pour le HNRP 2026
CALCULATE ( SUM ( FACT_FUNDING[Funding_USD] ),
            FACT_FUNDING[Funding_Level] = "PLAN_TOTAL" )

Funding USD (Off-plan) :=
CALCULATE ( SUM ( FACT_FUNDING[Funding_USD] ),
            FACT_FUNDING[Funding_Level] = "OFF_PLAN" )

Requirements USD (Cluster) :=
CALCULATE ( SUM ( FACT_FUNDING[Requirements_USD] ),
            FACT_FUNDING[Funding_Level] = "PLAN_CLUSTER" )

Funding USD (Cluster breakdown) :=              -- total 2026 = 1 470 465 928 (≠ total du plan)
CALCULATE ( SUM ( FACT_FUNDING[Funding_USD] ),
            FACT_FUNDING[Funding_Level] = "PLAN_CLUSTER" )

Flows Paid USD :=
CALCULATE ( SUM ( FACT_FUNDING_FLOWS[Amount_USD] ), FACT_FUNDING_FLOWS[status] = "paid" )

Flows Committed USD :=
CALCULATE ( SUM ( FACT_FUNDING_FLOWS[Amount_USD] ), FACT_FUNDING_FLOWS[status] = "commitment" )

Flows Pledged USD :=                            -- affiché à part ; jamais inclus dans « financé »
CALCULATE ( SUM ( FACT_FUNDING_FLOWS[Amount_USD] ), FACT_FUNDING_FLOWS[status] = "pledge" )

Flows Funded USD (Paid + Committed) := [Flows Paid USD] + [Flows Committed USD]

Flow Count := COUNTROWS ( FACT_FUNDING_FLOWS )

FTS Extract Date := DATE ( 2026, 12, 8 )        -- ou issue de DIM_SOURCE[HDX_Last_Modified]
```
🔶 Indicateurs dérivés à valider : — Classement (12/12/2026) : `% Funded (Cluster)` (l.228-230) est **non implémentable en l'état** en v1, car elle dépend d'un filtrage DIM_CLUSTER → FACT_FUNDING exclu de la v1 (avertissement l.2) ; elle reste par ailleurs soumise à O-24.
```DAX
% Funded (Plan) :=          -- recalcul : 51,05 % pour 2026 (FTS publie 51)
DIVIDE ( [Funding USD (Plan, FTS plan total)], [Requirements USD (Plan)] )

Funding Gap USD (Plan) :=   -- 0 si le plan est sur-financé ? Règle à valider
MAX ( [Requirements USD (Plan)] - [Funding USD (Plan, FTS plan total)], 0 )

% Funded (Cluster) :=       -- peut dépasser 100 % (MPC 155 %, Coordination 110 %)
IF ( HASONEVALUE ( DIM_CLUSTER[Cluster_Key] ),
     DIVIDE ( [Funding USD (Cluster breakdown)], [Requirements USD (Cluster)] ) )
```
Transparence de l'écart (page méthodologique, **sans correction**) :
```DAX
FTS Unreconciled Gap USD :=   -- 7 315 318 pour le HNRP 2026 : affiché, documenté, non réparti
[Funding USD (Cluster breakdown)] - [Funding USD (Plan, FTS plan total)]
```
**Croisement besoins ↔ financement (D-07)** — Classement (12/12/2026) : mesure ci-dessous **non implémentable en l'état** en v1 (filtrage DIM_CLUSTER → FACT_FUNDING exclu ; sélection JIAF par DIM_CLUSTER contraire à 5B-D03) ; conservée comme proposition documentaire ; D-07 est validée, mais les correspondances de clusters classées PROBABLE (O-07) ou NON RÉSOLUE restent ouvertes et ne peuvent pas être utilisées comme correspondances validées : seulement par correspondance VALIDÉE, via la table de référence BRIDGE_CLUSTER_MAPPING (sans relation physique) :
```DAX
Funding USD for JIAF Cluster (validated mapping only) :=
VAR _jiaf = VALUES ( DIM_CLUSTER[Cluster_Key] )          -- clusters JIAF sélectionnés
VAR _fts =
    CALCULATETABLE (
        VALUES ( BRIDGE_CLUSTER_MAPPING[FTS_Cluster_Key] ),
        TREATAS ( _jiaf, BRIDGE_CLUSTER_MAPPING[JIAF_Cluster_Key] ),
        BRIDGE_CLUSTER_MAPPING[Mapping_Status] = "VALIDÉE"
    )
RETURN
    IF ( HASONEVALUE ( DIM_CLUSTER[Cluster_Key] ),
         CALCULATE ( SUM ( FACT_FUNDING[Funding_USD] ),
                     FACT_FUNDING[Funding_Level] = "PLAN_CLUSTER",
                     TREATAS ( _fts, DIM_CLUSTER[Cluster_Key] ) ) )
```
(Renvoie BLANK pour Protection et RCF tant que leur correspondance reste PROBABLE.)

⛔ Ne jamais additionner `Funding USD (Plan…)`, `Funding USD (Off-plan)` et `Flows…` dans une même mesure. ⛔ Pas de ratio « financement par personne dans le besoin » tant que le périmètre (plan / hors plan, réfugiés inclus ou non) n'est pas validé (Q-25).

---
## 99 — Métadonnées et traçabilité
```DAX
Source Citation := SELECTEDVALUE ( DIM_SOURCE[Citation] )
Source Licence  := SELECTEDVALUE ( DIM_SOURCE[Licence] )
Source As-Of    := SELECTEDVALUE ( DIM_SOURCE[HDX_Last_Modified] )
```

## Paramètres Power BI recommandés (rappel, non appliqué)
- `Summarize by = None` sur toutes les clés, codes, années, `Severity_Score` et `People` (IPC).
- Colonnes de faits masquées, mesures seules exposées.
- Format : entiers avec séparateur de milliers ; USD en millions avec 1 décimale ; pourcentages avec 1 décimale.
