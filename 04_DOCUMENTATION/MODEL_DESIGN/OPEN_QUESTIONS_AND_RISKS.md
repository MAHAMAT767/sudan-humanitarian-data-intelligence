# OPEN_QUESTIONS_AND_RISKS — décisions, questions ouvertes, dépendances, limites
Version **0.3** — 10 décembre 2026. Intègre la résolution de O-01 (audit COD-AB) et de O-02 (décision A approuvée le 10/12/2026). Complétée le 11/12/2026 par l'inscription des arbitrages O-15 et O-16 (§6, mission DOC-O15-O16-01). Aucune règle de primauté documentaire n'est définie pour le projet : les décisions sont reproduites à l'identique ici et dans STAR_SCHEMA_DESIGN (§0 pour O-02, §9 pour O-15 et O-16). Complétée le 11/12/2026 par l'inscription des décisions 5B-D01 à 5B-D06 issues de l'audit correctif 5B et de leurs précisions complémentaires (§7, mission 5D). Pour ces six décisions seulement, le présent document est la référence unique : les autres documents y renvoient sans les recopier. Complétée le 12/12/2026 (mission 5F) : §4 point 6 (aucune relation DIM_CLUSTER → FACT_FUNDING en v1) ; §7, blocs 5B-D02, 5B-D03 et 5B-D05 (notes explicatives distinguées du texte approuvé). Le 12/12/2026 (mission 5H) : §4 point 6 (formulation sur D-07 corrigée) et point 7 (mesure combinée payé + engagé non retenue) ; modèle v1 réellement préparé décrit dans STAR_SCHEMA_DESIGN §10. Complétée le 18/12/2026 (mission de gouvernance cartographique) : décisions AG2-011 (option A) et AG2-012a inscrites au §8, règle correspondante au §4, point 11 (texte identique dans STAR_SCHEMA_DESIGN §8, point 10) ; aucune anomalie déclarée résolue.
Historique : la v0.2 remplaçait la v0.1. Les identifiants Q-xx de la v0.1 sont rappelés entre parenthèses pour la traçabilité.

## 1. Décisions validées (10/12/2026)
| ID | Décision | Questions v0.1 clôturées | Traduction dans la conception |
|---|---|---|---|
| D-01 | Référentiel géographique cible : **COD-AB OCHA**, après collecte et vérification. Le JIAF n'est pas le référentiel maître. En attendant, chaque source garde ses propres identifiants | Q-01 | DIM_GEO_DTM et DIM_GEO_HNO intérimaires ; DIM_GEOGRAPHY (COD-AB) en attente ; aucune relation entre géographies de sources différentes. COD-AB collecté et vérifié le 10/12/2026 (05_QUALITY_REPORTS/COD_AB_AUDIT_REPORT.md). Règle de raccordement : O-02 (résolue). Intégration technique non autorisée à ce stade. |
| D-02 | Populations séparées selon la source et la définition. DTM_IDP ≠ JIAF_IDP. Aucun rapprochement d'effectifs | Q-02 | 6 membres distincts dans DIM_POPULATION_GROUP ; aucune mesure inter-sources ; glossaire (DATA_DICTIONARY §5) |
| D-03 | Faits séparés : déplacements par lieu, par origine, financements agrégés, flux | Q-03, Q-16 | FACT_DISPLACEMENT, FACT_DISPLACEMENT_ORIGIN, FACT_FUNDING, FACT_FUNDING_FLOWS |
| D-04 | Toute table supplémentaire doit avoir un grain documenté et une justification analytique | — | Les tables besoins supplémentaires sont « proposées » (O-06) |
| D-05 | IPC : niveaux national, État et zone distincts ; v1 = national et État ; zones conservées séparément sans rattachement géographique automatique | Q-11, Q-14 (reportée) | FACT_FOOD_SECURITY (national + État) ; FACT_FOOD_SECURITY_AREA isolée ; DIM_IPC_LEVEL1 sans P-code |
| D-06 | Aucun pourcentage dont le dénominateur et la couverture ne sont pas établis | Q-12 (transformée en O-03) | Aucun % IPC en v1 ; mesures de QA seulement |
| D-07 | Correspondance des clusters JIAF ↔ FTS classée VALIDÉE / PROBABLE / NON RÉSOLUE ; seules les VALIDÉE sont utilisées automatiquement | Q-17 (en partie) | SOURCE_TO_MODEL_MAPPING §6 : 8 VALIDÉE, 2 PROBABLE et 5 NON RÉSOLUE côté JIAF ↔ FTS pays ; mesure de croisement filtrée sur VALIDÉE |

## 2. Décisions encore ouvertes
Priorité : **P1** = bloquant pour l'implémentation de la v1 ; **P2** = à trancher avant publication ; **P3** = amélioration ou v2.

### 2.1 Géographie
| ID | Question | Constat | Recommandation | Priorité |
|---|---|---|---|---|
| O-01 | Vérification du COD-AB : 18/188 ou 19/189 entités ? | La description HDX annonce 18 États et 188 localités ; l'avertissement du COD-PS dit que le COD-AB a 19/189 entités (Abyei) | **CLÔTURÉE le 10/12/2026 (audit COD-AB)** : 18 États et 188 localités soudanais (filtre `adm0_pcode` = 'SDN'). Abyei (`XAB`) et Hala'ib (`XHT`) sont des entités de niveau 0 distinctes, présentes en lignes supplémentaires (20 et 190 lignes). L'avertissement du COD-PS (19/189) ne correspond pas à la version actuelle. | — (clôturée) |
| O-02 | Règle de raccordement DTM et HNO → COD-AB | Les P-codes DTM et JIAF ont le format `SDnnnnn` ; 3 noms diffèrent ; `Ar Rahad` est présent deux fois | **RÉSOLUE le 10/12/2026 (décision A approuvée)** : voir « Résolution O-02 » sous ce tableau. (Recommandation initiale v0.2, remplacée : raccordement uniquement par identité exacte de P-code.) | — (résolue) |
| O-04 (Q-13) | IPC `Level 1` → admin1 COD-AB | 22 libellés pour 18 États | Reporté en v2 : table de correspondance manuelle validée par vous, après le COD-AB | P3 |
| O-05 (Q-14) | IPC `Area` → admin2 | Concordance variable selon les cycles ; 32 sites de déplacés | Reporté en v2 ; aucun rattachement en v1 (D-05) | P3 |


**Résolution O-02 — décision A (10/12/2026)**
> **RÉSOLUE le 10/12/2026 (décision A approuvée).**
> 1. Clés géographiques maîtresses : les P-codes officiels COD-AB `adm1_pcode` et `adm2_pcode` (format `SDN.xxx` / `SDN.xxx.xxx`).
> 2. Les localités DTM et JIAF/HNO correspondent au COD-AB par identité exacte entre leur code source (`SDnnnnn`) et le champ officiel `adm2_srcid`. Correspondance constatée lors de l'audit : DTM 185/185, retours DTM 84/84, JIAF 188/188.
> 3. Les États correspondent par identité exacte avec `adm1_srcid` (18/18).
> 4. Les codes et noms d'origine des sources sont conservés pour la traçabilité.
> 5. Les noms officiels COD-AB sont les noms d'affichage. Les variantes des sources sont conservées : SD02169 `Al lait` (DTM) ; SD15031 `Janub Aj Jazirah` et SD15033 `Sharg Aj Jazirah` (JIAF).
> 6. Abyei (`XAB`) et Hala'ib (`XHT`) restent des entités distinctes dans les références brutes. Ils sont exclus de DIM_GEOGRAPHY v1 (filtre `adm0_pcode` = 'SDN', vérifié : 18 États, 188 localités) et donc des agrégations nationales du Soudan.
>
> Cette résolution est documentaire. Elle **n'autorise ni jointure, ni transformation, ni intégration technique**.

### 2.2 Structure et chargement
| ID | Question | Recommandation | Priorité |
|---|---|---|---|
| O-06 | Valider ou rejeter les 3 tables besoins proposées (FACT_NEEDS_POPULATION_BASE, FACT_NEEDS_SEVERITY, FACT_NEEDS_NATIONAL) | Le grain et la justification sont documentés (STAR §3.2). Alternative pour FACT_NEEDS_NATIONAL : simples attributs de DIM_PLAN | P1 |
| O-08 (Q-04) | Origine DTM : relier les noms d'en-tête aux P-codes de la feuille ADMIN1 du **même** fichier ? | Oui (correspondance interne à la source, sans supposition), à confirmer | P1 |
| O-09 (Q-05) | Membre `ABROAD` pour « Returned from outside Sudan » | Oui | P2 |
| O-10 (Q-07) | Feuille MPC : exclure `Cluster PiN` et garder seulement la cible ? | Oui | P2 |
| O-11 (Q-08) | Exclure `Preliminary PiN` | Oui | P3 |
| O-12 (Q-09) | Indicateurs critiques de sévérité (couverture partielle) | Exclure de la v1 | P3 |
| O-13 (Q-10) | Feuille `PiN Historical Trend` (`CP New` = RCF, années non précisées) | Exclure de la v1 ; clarification OCHA (S-05) | P2 |
| O-14 (Q-15) | IPC level1, lignes doubles en janv. 2026 | Conserver ; somme par État autorisée ; aucune déduplication — Règle provisoire 5B-D05 (11/12/2026, §7) : valeur vide pour les mesures par État lorsque les lignes sont ambiguës ; la somme par État reste une recommandation non approuvée. O-14 reste ouvert | P2 |
| O-21 (Q-21) | Dimension des organisations bénéficiaires (FTS) | Facultatif en v1 | P3 |
| O-22 (Q-22) | Garder les zéros lors du dépivotage des origines DTM | Oui (traçabilité) | P3 |

### 2.3 Clusters et financement
| ID | Question | Recommandation | Priorité |
|---|---|---|---|
| O-07 | Correspondances PROBABLE : C-09 Protection, C-10 RCF ↔ Refugee Response, G-10 Enabling Services ↔ Logistics, G-11 Refugee Response ↔ Multi-sector | Garder « PROBABLE » (non utilisées) jusqu'à une confirmation documentaire (S-05) ou votre validation explicite | P2 |
| O-15 (Q-17) | Fichier de clusters pour FACT_FUNDING : global (codes stables, cohérent avec les flux) ou pays (libellés du plan) ? | **TRANCHÉE le 11/12/2026 (option C : fichier pays seul, plan 1514)** : voir §6 « Résolution O-15 ». (Recommandation initiale, remplacée : charger les deux sous un attribut `Cluster_System`, ou seulement le global.) | — (tranchée) |
| O-16 (Q-18) | Affichage de l'écart de 7 315 318 USD | **TRANCHÉE le 11/12/2026 (option A2)** : voir §6 « Résolution O-16 ». Aucune correction. (Recommandation initiale : deux mesures distinctes, chacune avec sa source, et une note méthodologique.) | — (tranchée) |
| O-17 (Q-19, Q-20) | Flux multi-clusters (21) et bailleur à type multiple | Membre `MULTIPLE`, libellés conservés | P2 |
| O-18 (Q-24) | Flux `Parked` (94) et `Pass through` (30) | Par défaut, tout inclure comme le fait le FTS, et afficher la ventilation par type — Règle provisoire 5B-D06 (11/12/2026, §7) : `Parked` et `Pass through` exclus des indicateurs principaux de flux et conservés dans les données ; `Carryover` reste dans les flux engagés provisoires. O-18 reste ouvert | P2 |
| O-19 (Q-26) | Hors plan 2026 : 125,15 M (requirements) contre 226,5 M (flux) | Deux chiffres présentés séparément, chacun avec sa source | P2 |
| O-20 (Q-27) | Années 2027-2029 et années à 2 plans | Filtre par défaut à valider | P3 |
| O-23 (Q-25) | Financement par personne dans le besoin | Ne pas le créer en v1 | P3 |

### 2.4 Indicateurs
| ID | Question | Recommandation | Priorité |
|---|---|---|---|
| O-03 (Q-12) | Établir, pour chaque cycle et chaque niveau IPC, le dénominateur et la couverture avant tout % | Utiliser les mesures de QA (DAX §03) pour produire une table de couverture ; vous décidez ensuite des % autorisés | P2 (v1 sans %) |
| O-24 | Indicateurs 🔶 hors IPC (part des déplacés, taux de ciblage, % financé, écart de financement…) | À valider un par un avant implémentation | P2 |
| O-25 | Usage du COD-PS (S-02) | Non recommandé en v1 | P3 |
| O-26 | Collecter les snapshots DTM 1-10 (S-03) pour une tendance | À décider | P3 |

## 3. Dépendances nécessitant une source supplémentaire
| ID | Dépendance | Source | Débloque | Action |
|---|---|---|---|---|
| S-01 | Référentiel géographique maître | COD-AB (`sdn_admin_boundaries.xlsx`, `sdn_admin_boundaries.geojson.zip`) | D-01, O-01, O-02, cartes, futures O-04/O-05 | Collecté et vérifié le 10/12/2026 : `06_REFERENCE_RAW/COD_AB_SDN/` (COD_AB_MANIFEST.csv) |
| S-02 | Population de référence alternative | COD-PS 2025 | — (optionnel) | Non recommandé en v1 |
| S-03 | Tendance des déplacements | DTM Snapshots 1-10 (HDX, CC BY) | O-26 | À décider |
| S-04 | Explication de l'écart FTS | Documentation ou contact FTS | O-16 (explication, pas l'affichage) | Lecture ou question |
| S-05 | Sigle RCF, périmètre Protection, feuille d'historique | Document HNRP 2026 (OCHA Sudan) | O-07, O-13 | Lecture documentaire |
| S-06 | Conditions d'utilisation OIM | Site DTM | R-01 | Lecture avant publication. Option B retenue pour le PBIX versionné : aucune donnée DTM (5B-D04, §7). S-06 reste ouvert |

## 4. Limites à respecter lors de l'implémentation
1. Fichiers RAW en lecture seule. Les exclusions de lignes ou de feuilles sont des règles de lecture tracées dans TRANSFORMATION_LOG.md, avec des contrôles de totaux.
2. Aucun P-code créé, déduit, corrigé ou complété. Utiliser les champs officiels `adm1_srcid` et `adm2_srcid` du COD-AB comme clés de correspondance (O-02) n'est ni une création ni une déduction de P-code.
3. Le COD-AB est vérifié, mais le régime géographique intérimaire (DIM_GEO_DTM, DIM_GEO_HNO) reste en vigueur jusqu'à une autorisation distincte d'intégration technique. Aucun visuel ne combine les géographies de sources différentes avant cette autorisation.
4. Aucune somme, différence ni ratio entre populations de sources différentes (D-02).
5. IPC : national et État seulement dans les analyses. Zones en consultation, sans carte ni agrégation. Projections étiquetées. Aucun % (D-05, D-06).
6. Clusters : croisement automatique seulement pour les correspondances VALIDÉE (D-07). Aucune relation, active ou inactive, entre DIM_CLUSTER et FACT_FUNDING en v1 (décision de conception de l'étape 5 ; STAR_SCHEMA_DESIGN §4.2 et §5.1). Cette exclusion ne vaut pas pour les autres usages de DIM_CLUSTER, distingués dans STAR §4.2. Les mesures DAX qui dépendent d'un filtrage DIM_CLUSTER → FACT_FUNDING sont non implémentables en l'état (DAX_MEASURES_PROPOSAL, avertissement l.2). D-07 est validée (§1) ; les correspondances de clusters JIAF ↔ FTS classées PROBABLE (O-07) ou NON RÉSOLUE (SOURCE_TO_MODEL_MAPPING §6) restent ouvertes et ne peuvent pas être utilisées comme correspondances validées. O-17 et AG2-009 restent ouverts.
7. FTS : les niveaux plan, hors plan, cluster et flux ne sont jamais additionnés ; les annonces sont exclues ; l'écart de 7,3 M est affiché sans correction. Traitement 5H (12/12/2026) : la mesure combinée `Flows Funded USD (Paid + Committed)` (DAX_MEASURES_PROPOSAL l.214) n'est pas retenue pour les indicateurs principaux de la v1 et n'est pas un montant reçu ; les flux payés et engagés restent des indicateurs séparés.
8. Indicateurs dérivés (🔶) : aucun n'est implémenté sans validation (O-24).
9. Chaque visuel affiche sa source et sa date de référence.
10. Toute nouvelle table doit documenter son grain et sa justification avant création (D-04).
11. Cartes géographiques (décisions AG2-011, option A, et AG2-012a, approuvées le 18/12/2026 ; texte complet : OPEN_QUESTIONS_AND_RISKS §8). Abyei (`XAB`) et Hala'ib (`XHT`) ne sont pas représentés sur la carte v1.7 ; ils restent exclus de DIM_GEOGRAPHY et des agrégations nationales (O-02, point 6). Leur absence est signalée explicitement et ne signifie pas que leur statut territorial est résolu ; aucune géométrie ni valeur humanitaire n'est inventée ou ajoutée. Chaque carte géographique concernée comporte un avertissement lisible reprenant fidèlement les avertissements officiels COD-AB pertinents ; la page « Sources et méthodologie » explique la provenance géographique, les exclusions et les limites. L'attribution et la licence CC BY-IGO sont traitées selon AG2-012b, qui reste ouverte.

## 5. Risques
| ID | Risque | Mitigation |
|---|---|---|
| R-01 | Licence DTM : CC BY sur HDX, mais l'onglet `Read Me` renvoie aux conditions OIM et à une citation imposée | Lire les conditions OIM (S-06) et citer au format OIM |
| R-02 | Un seul snapshot DTM | Pas de tendance en v1 (S-03) |
| R-03 | Volatilité du FTS (instantané du 08/12/2026) | Date d'extraction affichée |
| R-04 | Couverture IPC variable selon les cycles | Pas de % ni de tendance en v1 |
| R-05 | Pièges de lecture des Excel (en-têtes multi-lignes, lignes de totaux, ligne HXL, colonnes `Unnamed`, feuilles masquées, espaces dans les noms) | Règles de lecture explicites et contrôles de totaux |
| R-06 | Confusion projection / observation | Libellé du scénario obligatoire |
| R-07 | Libellés identiques, définitions différentes | Membres séparés par source, glossaire |
| R-08 | `refCode` avec tabulations ; fichier des flux en UTF-8 | Encodage forcé et contrôle des 37 colonnes |
| R-09 | Montants FTS négatifs (2) et nuls (42) | Conservés et documentés |
| R-10 | Aucune donnée de réponse | Pas de FACT_RESPONSE |
| R-11 | **Nouveau :** en régime intérimaire, l'utilisateur final peut croire que les géographies DTM et HNO sont réconciliées parce que les codes se ressemblent | Pages séparées par source et note « référentiel COD-AB en attente » |
| R-12 | **Nouveau :** les métadonnées COD-AB se contredisent (18/188 contre 19/189) | **Clos le 10/12/2026** : voir O-01. |
| R-13 | Confusion possible entre `adm2_pcode` (clé maître, format `SDN.xxx.xxx`) et `adm2_srcid` (clé de correspondance, format `SDnnnnn`). Une future version du COD-AB ou des sources pourrait modifier `srcid` | Nommage explicite des colonnes ; contrôle de correspondance (DTM 185/185, retours 84/84, JIAF 188/188, États 18/18) à refaire à chaque mise à jour d'une source |

## 6. Arbitrages inscrits le 11/12/2026 (O-15, O-16)
Texte identique dans STAR_SCHEMA_DESIGN §9.

**Résolution O-15 — option C (approuvée le 11/12/2026)**
> **TRANCHÉE le 11/12/2026 (option C approuvée).**
> 1. Le fichier de clusters pays (`fts_requirements_funding_cluster_sdn.csv`) est la seule source de ventilation par cluster de FACT_FUNDING dans la version 1. Le fichier `globalcluster` n'est pas utilisé pour cette ventilation.
> 2. Périmètre : HNRP 2026, plan 1514. Seules les lignes du plan 1514 (`id` = 1514, 14 lignes) sont retenues pour cette ventilation. Ce filtrage devra être tracé dans TRANSFORMATION_LOG lors d'une future mission d'implémentation.
> 3. Les niveaux PLAN_TOTAL, PLAN_CLUSTER et OFF_PLAN restent distincts et ne sont jamais additionnés. Le fichier pays ne contient que des plans : il n'alimente pas OFF_PLAN.
> 4. La valeur de la clé de cluster des lignes PLAN_TOTAL et OFF_PLAN reste à définir (AG2-001b ouvert).
> 5. Les clusters pays de FACT_FUNDING et les clusters globaux des flux FTS restent des classifications distinctes. Aucun filtre de cluster commun et aucune addition entre les deux systèmes (règle C6 de VISUAL-02.1).
> 6. L'attribut `Cluster_System` n'est pas requis dans FACT_FUNDING pour cette option. `DIM_CLUSTER[Source_System]` est maintenu.
> 7. La correspondance FTS pays ↔ FTS global (SOURCE_TO_MODEL_MAPPING §6.2) n'est pas utilisée dans les analyses de la v1. Aucun croisement entre les flux et les clusters pays n'est autorisé en v1.
> 8. C-15 reste NON RÉSOLUE.
>
> Limites : aucune analyse pluriannuelle par cluster ; toute extension à plusieurs années ou toute utilisation de la classification globale pour FACT_FUNDING nécessitera un nouvel arbitrage. Cette résolution **n'autorise ni chargement, ni filtrage effectif, ni transformation, ni jointure, ni modification du modèle ou des mesures DAX, ni opération Power BI**.

**Résolution O-16 — option A2 (approuvée le 11/12/2026)**
> **TRANCHÉE le 11/12/2026 (option A2 approuvée).**
> 1. Indicateur principal du plan : montant `funding` du fichier besoins/financement pour le plan 1514, soit 1 463 150 610 USD (valeur documentée). Libellé prudent : « Montant funding — fichier besoins/financement FTS ». Le libellé « financement reçu » n'est pas utilisé tant que la définition FTS de `funding` n'est pas confirmée.
> 2. Ventilation par cluster : fichier pays seul (O-15). Le contrôle O-16-CTRL-01 (11/12/2026, lecture seule) a confirmé, pour les 14 lignes du plan 1514, un total `funding` de 1 470 465 928 USD : 12 clusters identifiés pour 1 318 529 124 USD, « Not specified » pour 130 504 834 USD et « Multiple clusters/sectors (shared) » pour 21 431 970 USD, sans doublon.
> 3. Écart confirmé : 1 470 465 928 − 1 463 150 610 = 7 315 318 USD. Il peut être présenté dans la page Méthodologie & Sources comme la différence entre deux mesures issues de leurs sources respectives. Ce n'est ni un indicateur de performance, ni un déficit, ni une erreur de source. Aucune correction, répartition ou réconciliation artificielle.
> 4. Le total vérifié, la ventilation et l'écart portent toujours sur le même ensemble de lignes. Les lignes « Not specified » et « Multiple clusters/sectors (shared) » sont incluses dans le total et dans l'écart, même si elles sont affichées séparément. Toute exclusion future nécessite une décision explicite et un recalcul documenté. La règle d'affichage de ces deux catégories reste à définir (C-15 NON RÉSOLUE).
> 5. Les flux payés, engagés et annoncés restent distincts. Les annonces sont exclues du financement, et `funding` n'est jamais additionné aux flux.
>
> Réserves ouvertes : définition FTS de `funding` et cause de l'écart (S-04) ; AG2-001b ; AG2-002a ; O-19 ; O-20. Cette résolution est une règle de présentation : elle **ne vaut pas validation technique** et n'autorise ni chargement, ni transformation, ni modification du modèle ou des mesures DAX, ni opération Power BI.

## 7. Décisions issues de l'audit correctif 5B (approuvées le 11/12/2026)
Référence unique des décisions 5B-D01 à 5B-D06 et des précisions complémentaires approuvées pour D04 et D06 (mission 5D). Les autres documents du projet y renvoient sans les recopier. Les rapports de conception de l'étape 5 et de l'audit correctif 5B n'existent pas comme fichiers dans le projet. Ces décisions portent sur la conception de la version 1 : elles n'autorisent ni construction, ni transformation, ni opération Power BI ou Git, et ne résolvent aucune question ni aucune anomalie ouverte.

> **Numérotation des relations.** Les relations R7, R8 et R9 citées en 5B-D02 suivent la numérotation du rapport de conception de l'étape 5, **distincte de celle de STAR_SCHEMA_DESIGN §5.1**. Correspondance :
> - R7 (étape 5) : DIM_DATE → `FACT_DISPLACEMENT[Snapshot_Date]` — composante FACT_DISPLACEMENT de R1 (STAR §5.1) ;
> - R8 (étape 5) : DIM_DATE → `FACT_FUNDING_FLOWS[date]` — composante FACT_FUNDING_FLOWS[Flow_Date_Key] de R13 (STAR §5.1) ;
> - R9 (étape 5) : DIM_YEAR → `FACT_FUNDING[Year]` — composante FACT_FUNDING[Year_Date_Key] de R13 (STAR §5.1).
>
> Les autres composantes de R1 (FACT_DISPLACEMENT_ORIGIN) et de R13 (FACT_FOOD_SECURITY(_AREA)[Period_Start_Date_Key], FACT_HUMANITARIAN_NEEDS[Date_Key]) ne sont pas visées par 5B-D02 : leur statut est inchangé. Les relations R7 (DIM_PLAN), R8 (DIM_DONOR) et R9 (DIM_ANALYSIS_SCENARIO) de STAR §5.1 ne sont **pas** concernées.

> **5B-D01 — DIM_SOURCE.**
> - DIM_SOURCE reste une table de référence déconnectée.
> - Aucune relation active ou inactive avec les tables de faits en version 1.
> - Elle sert à documenter les sources, leurs licences, leurs empreintes et leurs dates.
> - Aucun filtrage des indicateurs de financement par la source.

> **5B-D02 — Relations temporelles.**
> - R7 : en attente.
> - R8 : en attente.
> - R9 : en attente.
> - Aucune DIM_DATE ou DIM_YEAR n'est nécessaire en version 1 sur la base de ces décisions.
> - Ne pas créer de relation temporelle non approuvée.
>
> *Note explicative — précision documentaire (missions 5C-5D), distincte du texte approuvé de la décision :* numérotation : voir l'encadré ci-dessus. AG2-002b reste ouvert.

> **5B-D03 — Clusters JIAF.**
> - Retenir la variante A.
> - Conserver `Cluster_Sheet` directement dans `FACT_HUMANITARIAN_NEEDS`.
> - Ne pas créer de dimension dédiée aux clusters JIAF en version 1.
> - Respecter les règles déjà approuvées concernant les PiN, les cibles, les clusters et l'IC.
>
> *Note explicative — précision documentaire (missions 5C-5D), distincte du texte approuvé de la décision :* cette décision ne règle ni le croisement besoins ↔ financement (D-07, O-07, O-10) ni AG2-009.

> **5B-D04 — Protection DTM / S-06.**
> - Retenir l'option B.
> - Ne pas intégrer les données DTM détaillées par localité dans le PBIX destiné au dépôt Git versionné.
> - Conserver la mention « En attente (S-06) » sur la page Déplacements.
> - Ne pas considérer cette décision comme une autorisation de supprimer ou modifier les fichiers DTM sources.
> - Maintenir les contrôles de protection des données déjà prévus.
>
> Précision complémentaire approuvée (mission 5D), pour le PBIX destiné au dépôt Git versionné :
> - Exclure toutes les données DTM : détaillées par localité, agrégées par État et totaux nationaux.
> - La page Déplacements affiche « En attente (S-06) ».
> - Ne supprimer, déplacer ou modifier aucun fichier DTM source ou préparé.
> - Ne pas considérer cette décision comme une autorisation de redistribution des données DTM.
> - Maintenir les contrôles de protection existants.
> - S-06 et le constat A-3 restent ouverts.

> **5B-D05 — IPC / O-14.**
> - Conserver provisoirement une valeur vide pour les mesures par État lorsque les lignes sont ambiguës.
> - Ne pas additionner automatiquement les doublons.
> - Ne pas modifier les données IPC sources.
> - L'arbitrage définitif sur la règle de calcul reste à traiter dans le cadre d'O-14.
>
> *Note explicative — précision documentaire (missions 5C-5D) ; ce n'est pas une nouvelle décision approuvée :* lignes ambiguës : plusieurs lignes pour un même scénario, un même État et une même phase (cycle de janvier 2026).

> **5B-D06 — Flux FTS / O-18.**
> - Exclure les flux `Parked` et `Pass through` des indicateurs principaux en attendant une clarification.
> - Ne pas supprimer ces flux des données préparées.
> - Ne pas les assimiler à des flux payés ou engagés.
> - Conserver O-18 ouvert.
>
> Précision complémentaire approuvée (mission 5D) :
> - Exclure `Parked` et `Pass through` des indicateurs principaux de flux.
> - Conserver ces lignes dans les données préparées.
> - Le flux `Carryover` de 5 000 000 USD, avec le statut `commitment`, reste inclus dans les flux engagés provisoires.
> - Conserver son identification distincte afin de pouvoir le contrôler.
> - Ne pas assimiler `Carryover` à un autre statut.
> - Cette règle ne modifie pas les montants `funding` de FACT_FUNDING ni les décisions O-16.
> - O-18 reste ouvert.

## 8. Décisions de gouvernance cartographique (approuvées le 18/12/2026 : AG2-011, AG2-012a)
Décisions du propriétaire du projet, approuvées le 18/12/2026 pour les anomalies AG2-011 et AG2-012a d'AUDIT_GLOBAL_MASTER_REGISTER. La règle qui en découle figure au §4 (point 11) et, au texte identique, dans STAR_SCHEMA_DESIGN §8 (point 10). Ces décisions ne déclarent aucune anomalie résolue, ne modifient ni le PBIX v1.7 ni ses visuels, et ne traitent pas AG2-012b.

**Décision AG2-011 — Abyei et Hala'ib : option A (approuvée le 18/12/2026)**
> 1. Pour la version v1.7, Abyei (`XAB`) et Hala'ib (`XHT`) ne sont pas représentés dans la carte.
> 2. Ils restent exclus de DIM_GEOGRAPHY et des agrégations nationales du Soudan, conformément à O-02 (point 6).
> 3. Leur absence de la carte est signalée explicitement : ces zones sont exclues du périmètre cartographique v1.7.
> 4. Leur absence ne signifie pas que leur statut territorial est résolu. Selon les avertissements officiels COD-AB, le statut d'Abyei n'est pas déterminé ; pour Hala'ib, les arcs du triangle de Hala'ib figurant dans le COD-AB ont été ajoutés pour la cartographie et ne sont pas des limites administratives OCHA.
> 5. Aucune géométrie ni valeur humanitaire n'est inventée ou ajoutée pour ces zones.

**Décision AG2-012a — Avertissements cartographiques (approuvée le 18/12/2026)**
> 1. Chaque carte géographique concernée comporte un avertissement lisible.
> 2. L'avertissement mentionne les réserves territoriales COD-AB pertinentes, reprises fidèlement des avertissements officiels COD-AB consignés dans le projet (COD_AB_AUDIT_REPORT §2 ; COD_AB_REQUIRED_FILES.md) : les noms et limites n'impliquent aucune reconnaissance par l'ONU ; la frontière Soudan / Soudan du Sud n'est pas déterminée ; le statut d'Abyei n'est pas déterminé ; les arcs de Bir Tawil et du triangle de Hala'ib ont été ajoutés pour la cartographie et ne sont pas des limites administratives OCHA.
> 3. La page « Sources et méthodologie » explique la provenance géographique, les exclusions et les limites.
> 4. L'attribution et la licence CC BY-IGO sont traitées conformément à AG2-012b, qui reste ouverte ; la présente décision ne la résout pas.
>
> Limites : aucune formulation juridique n'est ajoutée et aucune position n'est attribuée à l'ONU au-delà des avertissements COD-AB. Le texte original des avertissements, en anglais sur HDX, n'est pas conservé dans le projet : les formulations françaises consignées le 10/12/2026 font référence.

**Mise en œuvre constatée dans le PBIX v1.7** (lecture seule du 18/12/2026 ; constat, sans modification du PBIX ni des visuels) :
- Carte des 18 États (page 2) : la zone de texte placée sous la carte reprend la non-reconnaissance par l'ONU (formulée « reconnaissance officielle »), la frontière Soudan / Soudan du Sud et le statut d'Abyei, et indique qu'Abyei et le triangle de Hala'ib ne sont pas représentés. Elle ne précise pas que ces zones sont exclues du périmètre cartographique v1.7, ni que leur absence ne résout pas leur statut, et ne reprend pas l'avertissement sur les arcs de Hala'ib.
- Page « Sources et méthodologie » : la provenance COD-AB (OCHA FISS, HDX `cod-ab-sdn`, CC BY-IGO selon HDX, 18 États et 188 localités) et l'exclusion d'Abyei et de Hala'ib sont présentes ; les réserves territoriales COD-AB n'y figurent pas.
- La mise en conformité des visuels exige un GO distinct.
