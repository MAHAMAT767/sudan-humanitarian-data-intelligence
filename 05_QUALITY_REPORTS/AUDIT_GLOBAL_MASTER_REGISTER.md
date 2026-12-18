# AUDIT_GLOBAL_MASTER_REGISTER — Registre maître des anomalies
Projet : Sudan Humanitarian Data Intelligence (Power BI).
Créé le 11 décembre 2026 (mission REGISTRE-MAÎTRE-01). Ce document a été créé sans modifier aucun autre fichier du projet.
Révisé le 11 décembre 2026 (mission R-02) : corrections documentaires issues de l'audit R-01 (R01-01, R01-02, R01-03, R01-04, R01-05, R01-07, R01-08). Statuts, criticités après AG3, niveaux de preuve, totaux et verdicts inchangés. Complété le 11 décembre 2026 (mission 5D) par des renvois aux décisions 5B-D01 à 5B-D06 (OPEN_QUESTIONS_AND_RISKS §7) : fiches AG2-001a, AG2-001b, AG2-005c et AG2-006, §6 et §10 ; statuts, criticités, niveaux de preuve, totaux et verdicts inchangés.
Complété le 18 décembre 2026 (mission de gouvernance cartographique, GO du propriétaire du 18/12/2026) : décisions AG2-011 (option A) et AG2-012a inscrites dans OPEN_QUESTIONS_AND_RISKS §8 ; fiches AG2-011 et AG2-012a annotées ; §6.5, §8 et §10 complétés. Statuts, criticités, niveaux de preuve, totaux et verdicts inchangés ; aucune anomalie déclarée résolue.

---
## §1 — Objet et statut du registre
Ce document est le **registre maître** de suivi des anomalies documentaires et techniques du projet. Il consolide les constats des audits AUDIT-GLOBAL-01, 01B, 01C, 02 et 03.

Il **ne constitue pas** :
- une autorisation d'implémentation, d'intégration des données ou d'opération Power BI ;
- une validation technique du modèle (aucune relation ni mesure n'a été créée ni testée) ;
- une validation juridique (aucune licence ni condition d'utilisation n'a été vérifiée auprès de ses textes officiels) ;
- une décision : les arbitrages listés en §6 restent tous **en attente** du propriétaire du projet.

Aucune anomalie n'est déclarée corrigée dans ce registre. Les corrections recommandées n'ont pas été appliquées.

Référentiel des lignes : sauf mention contraire, les numéros de ligne renvoient aux versions des documents en place au 11/12/2026. Numérotation des relations (précision du 12/12/2026, mission 5H) : les numéros R1 à R14 cités sans autre précision dans les fiches renvoient à STAR §5.1 ; la numérotation du rapport de conception de l'étape 5, distincte, est toujours signalée comme telle, et les relations sont identifiées par leurs tables et colonnes dans OPEN §7 et STAR §10.3. Documents :
- OPEN_QUESTIONS_AND_RISKS.md v0.3 (« OPEN ») ;
- STAR_SCHEMA_DESIGN.md v0.3 (« STAR ») ;
- SOURCE_TO_MODEL_MAPPING.md v0.3 (« MAPPING ») ;
- DATA_DICTIONARY.md v0.3 (« DICT ») ;
- DAX_MEASURES_PROPOSAL.md v0.2 (« DAX »), tous dans `04_DOCUMENTATION/MODEL_DESIGN/` ;
- PILOT_QC_REPORT.md (« PILOT_QC ») et COD_AB_AUDIT_REPORT.md (« COD_AB_AUDIT »), dans `05_QUALITY_REPORTS/` ;
- COD_AB_REQUIRED_FILES.md (« COD_AB_REQUIRED »), dans `04_DOCUMENTATION/MODEL_DESIGN/`.

---
## §2 — Historique des audits
| Ordre | Audit | Objectif | Apports | Limites |
|---|---|---|---|---|
| 1 | AUDIT-GLOBAL-01 (10/12/2026) | Audit global en lecture seule des documents de conception v0.3 | 26 constats : 5 majeurs (MAJ-1 à MAJ-5), 11 modérés (mod-1 à mod-11), 10 mineurs (min-1 à min-10) | Lignes tronquées à l'affichage, relues en 01B. Présenté uniquement dans la conversation, aucun fichier |
| 2 | AUDIT-GLOBAL-01B (10/12/2026) | Vérification approfondie des constats de 01 | 6 nouveaux constats (N-1 à N-6) ; requalifications ; correction du nombre de renvois Q-xx (19 et non 21) | Présenté uniquement dans la conversation, aucun fichier |
| 3 | AUDIT-GLOBAL-01C (10-11/12/2026) | Consolidation des audits 01 et 01B en registre ANO-01 à ANO-32 | Décompte corrigé : 29 anomalies certaines (2 majeures, 13 modérées, 14 mineures) et 3 à confirmer | Classement conservé ; contenu détaillé non conservé |
| 4 | AUDIT-GLOBAL-02 (11/12/2026) | Nouvel audit indépendant en lecture seule, à partir des seuls documents actuels | 25 anomalies AG2-001 à AG2-025, avec fichiers, lignes et extraits | Analyse DAX textuelle uniquement ; aucune donnée brute lue. Rapport complet présenté uniquement dans la conversation ; aucun fichier dans le projet |
| 5 | AUDIT-GLOBAL-03 (11/12/2026) | Contre-vérification ciblée d'AG2 | Découpage en 35 lignes ; 2 nouveaux sous-constats ; nuances et reclassements | Aucune donnée brute, aucune simulation Power BI, aucune consultation juridique ni externe. Rapport complet présenté uniquement dans la conversation ; aucun fichier dans le projet |

**Perte des preuves historiques.** Après la limitation de contexte de la conversation, les descriptions, extraits, références de lignes et corrections proposées des audits 01, 01B et 01C **ne sont pas récupérables**. Seuls subsistent la correspondance des identifiants, la criticité, le statut et quelques indices. Ces audits ne sont donc pas utilisés comme preuve dans ce registre. Leur classement est conservé en §5.3 pour la traçabilité.

**Disponibilité des rapports AG2 et AG3.** Les rapports complets AUDIT-GLOBAL-02 et AUDIT-GLOBAL-03 **ne sont pas enregistrés dans le projet**. Ils n'existent que dans l'historique de la conversation. Ce registre en est la seule trace conservée sur disque. La vérification de fidélité de ce registre (audit R-01 du 11/12/2026) s'est appuyée sur le texte disponible dans cet historique, et non sur des fichiers du projet.

---
## §3 — Méthode de consolidation
### 3.1 Statuts (issus d'AG3)
| Statut | Définition |
|---|---|
| CONFIRMÉE | Preuve suffisante dans les documents actuels |
| NUANCÉE | Le constat existe, mais sa formulation ou sa conséquence a été réduite. La mention « écartée » signale un constat qui n'est pas retenu comme anomalie et qui reste listé pour la traçabilité |
| RECLASSÉE | Statut attribué par AG3 lorsqu'il a jugé inadaptée la criticité d'une anomalie AG2 et l'a modifiée. Il s'applique aux anomalies non découpées dont la criticité a changé (AG2-007, 010, 011) et au seul sous-constat qu'AG3 a explicitement reclassé (AG2-004a) |
| NON RETROUVÉE | Le constat n'est plus présent dans les documents actuels |
| NON VÉRIFIABLE | La preuve nécessaire dépasse le périmètre autorisé (données brutes, Power BI, textes juridiques, document non disponible) |
| NOUVEAU SOUS-CONSTAT | Constat apparu lors de la contre-vérification AG3, rattaché à une anomalie AG2 |

### 3.1 bis Règles d'application des statuts
Le statut décrit le résultat de la contre-vérification AG3. Il est distinct de la criticité, et un changement de criticité n'entraîne pas à lui seul le statut RECLASSÉE.

| Cas | Traitement dans ce registre | Lignes concernées |
|---|---|---|
| Anomalie AG2 non découpée dont la criticité a changé | RECLASSÉE | AG2-007, 010, 011 |
| Anomalie AG2 non découpée dont le statut a changé sans changement de criticité | NUANCÉE ou NON VÉRIFIABLE, selon AG3 | Par exemple AG2-006, 008, 009, 013, 022, 025 |
| Sous-constat issu du découpage d'une anomalie AG2, dont la criticité a été réévaluée | Statut attribué par AG3 au sous-constat (CONFIRMÉE, NUANCÉE…). La réévaluation d'un sous-constat n'est pas un reclassement, sauf si AG3 l'a explicitement reclassé | AG2-004b (CONFIRMÉE), 005a (CONFIRMÉE), 005b à 005d (NUANCÉE), 012b (NUANCÉE), et AG2-004a (RECLASSÉE explicitement par AG3) |
| Sous-constat nuancé sans changement de statut supplémentaire | NUANCÉE | Par exemple AG2-001a, 012b |
| Constat écarté | NUANCÉE (écartée), criticité « sans objet », conservé pour la traçabilité | AG2-005e |

Cas particulier : pour AG2-012b, AG3 indique « NUANCÉE (modéré → mineur) ». Le registre conserve le statut NUANCÉE attribué par AG3 et indique la criticité révisée dans la fiche.

La criticité d'origine dans AG2 et la criticité après AG3 sont indiquées dans le tableau §5.1 et dans le champ « Origine AG2 » de chaque fiche. Pour un sous-constat, la criticité d'origine est celle de l'anomalie AG2 groupée dont il est issu.

### 3.2 Niveaux de preuve
| Niveau | Définition |
|---|---|
| confirmé | Établi par le texte actuel des documents (lecture, comparaison ou arithmétique sur des chiffres documentés) |
| probable | Fortement indiqué, mais dépend d'un comportement non testé ou d'une source non certifiable |
| non résolu | Impossible à établir dans le périmètre autorisé |

### 3.3 Criticité
Les valeurs possibles sont : bloquant, majeur, modéré, mineur et « sans objet » (constat écarté ou non qualifiable).

**Criticité et preuve sont indépendantes.** La criticité mesure l'effet si le constat est avéré. Le niveau de preuve mesure la solidité de l'établissement du constat. Une anomalie peut être mineure et confirmée, ou majeure et conditionnelle.

---
## §4 — Synthèse statistique
Totaux d'AG3, recomptés indépendamment à partir des 35 lignes du §5.

| Statut | Nombre |
|---|---|
| CONFIRMÉE | 15 |
| NUANCÉE (dont 1 écartée : AG2-005e) | 10 |
| RECLASSÉE | 4 |
| NON RETROUVÉE | 0 |
| NON VÉRIFIABLE | 4 |
| NOUVEAU SOUS-CONSTAT | 2 |
| **Total** | **35** |

| Criticité | Nombre |
|---|---|
| Bloquant | 0 |
| Majeur | 1 |
| Modéré | 7 |
| Mineur | 24 |
| Sans objet | 3 |
| **Total** | **35** |

| Niveau de preuve | Nombre |
|---|---|
| confirmé | 29 |
| probable | 2 |
| non résolu | 4 |
| **Total** | **35** |

Vérification des sommes :
- statuts : 15 + 10 + 4 + 0 + 4 + 2 = 35 ;
- criticités : 0 + 1 + 7 + 24 + 3 = 35 ;
- preuves : 29 + 2 + 4 = 35.

Aucune incohérence n'a été constatée lors du recomptage.

---
## §5 — Registre détaillé
### 5.1 Tableau récapitulatif
| ID | Statut | Criticité AG2 (origine) | Criticité après AG3 | Preuve | Préalable à l'implémentation |
|---|---|---|---|---|---|
| AG2-001a | NUANCÉE | Majeur | Majeur (conditionnel) | confirmé | Oui |
| AG2-001b | NOUVEAU SOUS-CONSTAT | — (nouveau) | Modéré | probable | Oui |
| AG2-002a | CONFIRMÉE | Modéré | Modéré | confirmé | Oui |
| AG2-002b | NOUVEAU SOUS-CONSTAT | — (nouveau) | Mineur | confirmé | Oui (mesures de flux) |
| AG2-003 | CONFIRMÉE | Modéré | Modéré | confirmé | Oui |
| AG2-004a | RECLASSÉE | Modéré (AG2-004) | Mineur | confirmé | Non |
| AG2-004b | CONFIRMÉE | Modéré (AG2-004) | Mineur | confirmé | Oui |
| AG2-005a | CONFIRMÉE | Modéré (AG2-005) | Mineur | confirmé | Oui |
| AG2-005b | NUANCÉE | Modéré (AG2-005) | Mineur | confirmé | Non |
| AG2-005c | NUANCÉE | Modéré (AG2-005) | Mineur | confirmé | Oui |
| AG2-005d | NUANCÉE | Modéré (AG2-005) | Mineur | confirmé | Oui |
| AG2-005e | NUANCÉE (écartée) | Modéré (AG2-005) | Sans objet | confirmé | Non |
| AG2-006 | NUANCÉE | Modéré | Modéré | confirmé | Oui |
| AG2-007 | RECLASSÉE | Modéré | Mineur | confirmé | Oui |
| AG2-008 | NUANCÉE | Modéré | Modéré | confirmé | Oui |
| AG2-009 | NUANCÉE | Modéré | Modéré | confirmé | Oui |
| AG2-010 | RECLASSÉE | Modéré | Mineur | confirmé | Oui |
| AG2-011 | RECLASSÉE | Modéré | Mineur | confirmé | Non |
| AG2-012a | CONFIRMÉE | Modéré (AG2-012) | Modéré | confirmé | Non (oui pour publier) |
| AG2-012b | NUANCÉE | Modéré (AG2-012) | Mineur | confirmé | Non |
| AG2-012c | NON VÉRIFIABLE | Modéré (AG2-012) | Sans objet | non résolu | Non (oui pour publier) |
| AG2-013 | NON VÉRIFIABLE | Mineur | Mineur | non résolu | Non |
| AG2-014 | CONFIRMÉE | Mineur | Mineur | confirmé | Oui |
| AG2-015 | CONFIRMÉE | Mineur | Mineur | confirmé | Non |
| AG2-016 | CONFIRMÉE | Mineur | Mineur | confirmé | Oui |
| AG2-017 | CONFIRMÉE | Mineur | Mineur | confirmé | Non |
| AG2-018 | CONFIRMÉE | Mineur | Mineur | confirmé | Oui |
| AG2-019 | CONFIRMÉE | Mineur | Mineur | confirmé | Non |
| AG2-020 | CONFIRMÉE | Mineur | Mineur | confirmé | Non |
| AG2-021 | CONFIRMÉE | Mineur | Mineur | confirmé | Non |
| AG2-022 | NUANCÉE | Mineur | Mineur | probable | Non |
| AG2-023 | CONFIRMÉE | Mineur | Mineur | confirmé | Non |
| AG2-024a | CONFIRMÉE | Mineur (AG2-024) | Mineur | confirmé | Non (TRANSFORMATION_LOG à créer au début de l'implémentation) |
| AG2-024b | NON VÉRIFIABLE | Mineur (AG2-024) | Sans objet | non résolu | Non |
| AG2-025 | NON VÉRIFIABLE | Mineur | Mineur | non résolu | Non |

### 5.2 Fiches détaillées

#### AG2-001a
- **Origine AG2 :** AG2-001 (double comptage FTS) — majeur, confirmé dans AG2. Criticité : AG2 majeur → après AG3 majeur (conditionnel), inchangée.
- **Ancien identifiant :** correspondance non établie (rapprochement possible avec ANO-30, qui dépendait de O-15 ; non démontré).
- **Constat :** si les deux fichiers FTS de clusters (pays et global) sont chargés dans FACT_FUNDING, comme le permet une option d'O-15, les mesures de niveau PLAN_CLUSTER additionnent les deux systèmes, faute de filtre interne. FACT_FUNDING n'a pas de colonne `Cluster_System`.
- **Fichiers et lignes :** OPEN l.57 ; STAR l.63, l.99, l.101, l.111, l.119 (R6), l.127 (R14) ; DAX l.197-203 ; PILOT_QC l.165 ; MAPPING l.183.
- **Résultat AG3 :**
  - le schéma permet un filtrage extérieur par `DIM_CLUSTER[Source_System]` (R6) ou par DIM_SOURCE (R14), donc le double comptage **n'est pas inévitable** ;
  - le risque existe lorsque les deux fichiers sont chargés et que le contexte d'affichage ne filtre pas le système ;
  - le montant exact d'environ 2,94 Md USD passe de confirmé à probable, car G-13 (MAPPING l.183) montre que les deux fichiers n'ont pas la même composition.
- **Statut :** NUANCÉE
- **Criticité :** Majeur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-15 — tranché le 11/12/2026 (option C : fichier pays seul pour la ventilation de FACT_FUNDING en v1). Le scénario de double comptage entre systèmes est écarté pour FACT_FUNDING par ce choix ; l'anomalie n'est pas déclarée résolue et redeviendrait applicable si le fichier global était chargé. Depuis 5B-D01 (11/12/2026, OPEN_QUESTIONS_AND_RISKS §7), DIM_SOURCE est déconnectée : aucun filtrage par DIM_SOURCE n'existe en v1. Annotation 5F (12/12/2026) : aucune relation DIM_CLUSTER → FACT_FUNDING en v1 (STAR_SCHEMA_DESIGN §5.1 ; OPEN_QUESTIONS_AND_RISKS §4 point 6) : aucun filtrage par DIM_CLUSTER n'atteint FACT_FUNDING. L'anomalie n'est pas déclarée résolue.
- **Préalable à l'implémentation :** oui.
- **Correction recommandée :** si les deux fichiers sont gardés, protéger chaque mesure en interne (filtre sur un seul système, ou résultat vide si plusieurs systèmes sont visibles). Ne pas compter sur un segment.
- **Limite de vérification :** comportement non testé dans Power BI ; montant exact non vérifié sur les données brutes.

#### AG2-001b
- **Origine AG2 :** sous-constat apparu en AG3 à partir d'AG2-001 (majeur dans AG2). Criticité d'origine : sans objet (nouveau sous-constat) ; après AG3 : modéré.
- **Ancien identifiant :** correspondance non établie.
- **Constat :** la valeur de `FTS_Cluster_Key` pour les lignes PLAN_TOTAL et OFF_PLAN de FACT_FUNDING n'est pas définie, alors que le grain est commun aux trois niveaux. Si cette clé est vide, un filtre sur DIM_CLUSTER (ou sur DIM_SOURCE réduit au fichier de clusters) exclurait ces lignes. `FTS Unreconciled Gap USD` rapprocherait alors une valeur de cluster d'un total de plan vide : la protection de AG2-001a casserait la mesure d'écart.
- **Fichiers et lignes :** STAR l.63 ; MAPPING l.102 ; DAX l.234-235.
- **Résultat AG3 :** l'absence de définition est confirmée ; le comportement de filtrage est probable mais non testé.
- **Statut :** NOUVEAU SOUS-CONSTAT
- **Criticité :** Modéré
- **Preuve :** probable
- **Dépendance ou arbitrage :** O-15 et O-16 — tranchés le 11/12/2026 (O-15 option C ; O-16 option A2). Ils ne fixent pas la valeur de la clé de cluster des lignes PLAN_TOTAL et OFF_PLAN, qui reste à définir : l'anomalie reste ouverte. Depuis 5B-D01 (11/12/2026, OPEN_QUESTIONS_AND_RISKS §7), DIM_SOURCE est déconnectée : aucun filtrage par DIM_SOURCE n'existe en v1. Annotation 5F (12/12/2026) : aucune relation DIM_CLUSTER → FACT_FUNDING en v1 (STAR_SCHEMA_DESIGN §5.1 ; OPEN_QUESTIONS_AND_RISKS §4 point 6) : aucun filtrage par DIM_CLUSTER n'atteint FACT_FUNDING. L'anomalie n'est pas déclarée résolue.
- **Préalable à l'implémentation :** oui.
- **Correction recommandée :** définir un membre de cluster explicite pour les niveaux PLAN_TOTAL et OFF_PLAN, ou faire ignorer les filtres de cluster et de source par la mesure d'écart.
- **Limite de vérification :** aucune simulation Power BI.

#### AG2-002a
- **Origine AG2 :** AG2-002 — modéré. Criticité après AG3 : modéré (inchangée).
- **Ancien identifiant :** correspondance historique avec ANO-12 non établie.
- **Constat :** les mesures FTS agrégées n'ont aucune protection par plan ou par année. Leurs commentaires supposent le plan 1514 et l'année 2026.
  - `Funding Gap USD (Plan)` applique `MAX(…;0)` au total agrégé.
  - `% Funded (Plan)` donne un ratio pondéré si plusieurs plans sont visibles.
  - `FTS Unreconciled Gap USD` n'a aucun filtre.
  - 2007 et 2014 comptent 2 plans chacun.
- **Fichiers et lignes :** DAX l.185-203, l.222-226, l.234-235 ; STAR l.120 (R7), l.126 (R13) ; MAPPING l.133 ; OPEN l.62.
- **Résultat AG3 :** confirmé. Les relations R7 et R13 permettent un filtre extérieur, mais les mesures n'imposent rien. La mesure « Funding Rate % (Plan) » citée dans la mission AG3 n'existe pas : la mesure correspondante est `% Funded (Plan)` (DAX l.222).
- **Statut :** CONFIRMÉE
- **Criticité :** Modéré
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-20 (P3, priorité probablement sous-estimée), O-24.
- **Préalable à l'implémentation :** oui.
- **Correction recommandée :** ajouter un garde-fou `HASONEVALUE(DIM_PLAN[Plan_Key])` aux taux et écarts ; calculer l'écart plan par plan avant d'agréger.
- **Limite de vérification :** valeurs sans filtre non calculées (données brutes et Power BI exclus).

#### AG2-002b
- **Origine AG2 :** sous-constat apparu en AG3 à partir d'AG2-002 (modéré dans AG2). Criticité d'origine : sans objet (nouveau sous-constat) ; après AG3 : mineur.
- **Ancien identifiant :** correspondance non établie.
- **Constat :** un filtre d'année sur les flux passe par la date du flux (`Flow_Date_Key`), alors que les chiffres de référence du rapport pilote utilisent l'année d'utilisation. 20 flux ont une année d'utilisation de début antérieure à 2026.
- **Fichiers et lignes :** MAPPING l.109 ; DICT l.187 ; PILOT_QC l.166.
- **Résultat AG3 :** confirmé par le texte.
- **Statut :** NOUVEAU SOUS-CONSTAT
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-19, O-20.
- **Préalable à l'implémentation :** oui, pour les mesures de flux.
- **Correction recommandée :** documenter l'année qui filtre les flux.
- **Limite de vérification :** aucune.

#### AG2-003
- **Origine AG2 :** AG2-003 — modéré. Criticité après AG3 : modéré (inchangée).
- **Ancien identifiant :** correspondance non établie (rapprochement possible avec ANO-02, dont seule la référence « DICT l.145 » est connue ; non démontré).
- **Constat :** MAPPING (« Ne pas importer ; recalcul en DAX ») et DICT (« Ne pas importer, recalculer ») prescrivent de recalculer les pourcentages IPC. Cela contredit D-06 et l'interdiction de tout recalcul en v1.
- **Fichiers et lignes :** MAPPING l.84 ; DICT l.145 ; OPEN l.13 ; STAR l.155 ; DAX l.180.
- **Résultat AG3 :** confirmé (relecture du texte).
- **Statut :** CONFIRMÉE
- **Criticité :** Modéré
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-03.
- **Préalable à l'implémentation :** oui.
- **Correction recommandée :** remplacer ces consignes par « non importé ; aucun recalcul en v1 (D-06, O-03) ».
- **Limite de vérification :** aucune.

#### AG2-004a
- **Origine AG2 :** AG2-004 — modéré. Criticité après AG3 : mineur (reclassement explicite par AG3).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** FACT_DISPLACEMENT_ORIGIN et FACT_FUNDING_FLOWS, validées par D-03, restent marquées « à approuver » (➕) dans MAPPING. FACT_FUNDING y reste en « Proposition ⚠ ».
- **Fichiers et lignes :** MAPPING l.18, l.21, l.23, l.93, l.95, l.108-111 ; OPEN l.10 ; STAR l.58-64.
- **Résultat AG3 :** confirmé ; risque de mauvaise lecture limité, car D-03 et STAR concordent et MAPPING l.3 renvoie lui-même aux décisions.
- **Statut :** RECLASSÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** aucune (FACT_FUNDING : variante en attente de O-15).
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** retirer ➕ et ⚠ des éléments validés par D-03.
- **Limite de vérification :** aucune.

#### AG2-004b
- **Origine AG2 :** AG2-004 (DIM_IPC_PHASE). Criticité d'origine d'AG2-004 : modéré (anomalie groupée) ; criticité du sous-constat après AG3 : mineur (réévaluation, statut CONFIRMÉE attribué par AG3).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** DIM_IPC_PHASE n'est approuvée par aucune décision (D-05 ne la cite pas). STAR la présente sans statut, MAPPING la marque ➕ (à approuver) et DAX l'utilise. Son statut est indéterminé.
- **Fichiers et lignes :** OPEN l.12 ; STAR l.103, l.123 (R10) ; MAPPING l.75, l.82, l.135.
- **Résultat AG3 :** confirmé.
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** validation de la dimension par le propriétaire.
- **Préalable à l'implémentation :** oui (les mesures IPC en dépendent).
- **Correction recommandée :** statuer sur la dimension, puis aligner les documents.
- **Limite de vérification :** aucune.

#### AG2-005a
- **Origine AG2 :** AG2-005 (sous-constat O-09). Criticité d'origine d'AG2-005 : modéré (anomalie groupée) ; criticité du sous-constat après AG3 : mineur (réévaluation, statut CONFIRMÉE attribué par AG3).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** la recommandation O-09 (membre `ABROAD`, P2, non approuvée) est intégrée à STAR (`Origin_Type (STATE / ABROAD)`) et au DAX (`Returnees from Abroad (DTM)`) sans mention « en attente ». MAPPING la signale correctement (⚠ Q-05).
- **Fichiers et lignes :** OPEN l.44 ; STAR l.83 ; DAX l.36-39 ; MAPPING l.36.
- **Résultat AG3 :** confirmé ; c'est une recommandation, pas une décision.
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-09 (P2).
- **Préalable à l'implémentation :** oui (FACT_DISPLACEMENT_ORIGIN).
- **Correction recommandée :** marquer « recommandation, en attente de O-09 » dans STAR et DAX.
- **Limite de vérification :** aucune.

#### AG2-005b
- **Origine AG2 :** AG2-005 (sous-constat O-13). Criticité d'origine d'AG2-005 : modéré (anomalie groupée) ; criticité du sous-constat après AG3 : mineur (réévaluation, statut NUANCÉE attribué par AG3).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** DICT écrit « Feuille non retenue pour le modèle v1 » à propos de la feuille `PiN Historical Trend`, alors que O-13 est ouvert (P2).
- **Fichiers et lignes :** OPEN l.48 ; DICT l.103 ; MAPPING l.70.
- **Résultat AG3 :** formulation trop affirmative, mais DICT renvoie à OPEN et l'exclusion est le choix prudent par défaut.
- **Statut :** NUANCÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-13 (P2), S-05.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** reformuler en « non retenue en attente de O-13 ».
- **Limite de vérification :** aucune.

#### AG2-005c
- **Origine AG2 :** AG2-005 (sous-constat O-14). Criticité d'origine d'AG2-005 : modéré (anomalie groupée) ; criticité du sous-constat après AG3 : mineur (réévaluation, statut NUANCÉE attribué par AG3).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** STAR §7 présente comme une règle « Leur somme par État est autorisée » pour les lignes doubles IPC de janvier 2026, alors que O-14 est ouvert (P2).
- **Fichiers et lignes :** OPEN l.49 ; STAR l.159 ; MAPPING l.90.
- **Résultat AG3 :**
  - « conserver » et « ne pas dédupliquer » relèvent d'une règle générale indépendante de l'arbitrage (aucune suppression silencieuse de lignes : OPEN l.84, STAR l.175) ;
  - seule la règle de somme par État est une recommandation non approuvée.
- **Statut :** NUANCÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-14 (P2). Règle provisoire 5B-D05 (11/12/2026, OPEN_QUESTIONS_AND_RISKS §7) : valeur vide en cas de lignes ambiguës ; la somme par État n'est pas appliquée. O-14 reste ouvert.
- **Préalable à l'implémentation :** oui (IPC niveau État).
- **Correction recommandée :** isoler la règle de somme et la marquer « en attente de O-14 ».
- **Limite de vérification :** composition des lignes doubles non vérifiée (données brutes).

#### AG2-005d
- **Origine AG2 :** AG2-005 (sous-constat O-17). Criticité d'origine d'AG2-005 : modéré (anomalie groupée) ; criticité du sous-constat après AG3 : mineur (réévaluation, statut NUANCÉE attribué par AG3).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** MAPPING §6.3 écrit « Ils sont affectés au membre « MULTIPLE » » comme une règle, alors que O-17 est ouvert (P2). Le membre MULTIPLE n'apparaît pas dans DIM_CLUSTER (STAR l.99).
- **Fichiers et lignes :** OPEN l.59 ; MAPPING l.112, l.114, l.189 ; STAR l.99.
- **Résultat AG3 :**
  - l'exclusion des flux multi-clusters des comparaisons découle de D-07 : c'est une règle valide ;
  - seule l'affectation au membre MULTIPLE est une recommandation ;
  - le volet « bailleur à type multiple » n'est écrit comme règle nulle part.
- **Statut :** NUANCÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-17 (P2).
- **Préalable à l'implémentation :** oui (FACT_FUNDING_FLOWS).
- **Correction recommandée :** marquer l'affectation à MULTIPLE « en attente de O-17 ».
- **Limite de vérification :** aucune.

#### AG2-005e
- **Origine AG2 :** AG2-005 (sous-constat O-22). Criticité d'origine d'AG2-005 : modéré (anomalie groupée) ; après AG3 : sans objet (constat écarté).
- **Ancien identifiant :** correspondance non établie.
- **Constat initial :** « ≤ 4 926 (zéros compris) » (STAR) aurait présenté O-22 (garder les zéros) comme acquis.
- **Fichiers et lignes :** OPEN l.51 ; STAR l.62.
- **Résultat AG3 :** **écarté comme anomalie.** Le texte est une estimation d'un nombre maximal de lignes, vraie quelle que soit la décision sur O-22. Ce n'est ni une règle ni une décision. Conservé ici uniquement pour la traçabilité.
- **Statut :** NUANCÉE (écartée)
- **Criticité :** Sans objet
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-22 reste ouvert (P3), indépendamment de ce constat.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** aucune.
- **Limite de vérification :** aucune.

#### AG2-006
- **Origine AG2 :** AG2-006 — modéré. Criticité après AG3 : modéré (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** DICT impose de filtrer `flowType` (« voir STAR §7 »), mais STAR §7 ne contient aucune règle sur `flowType`. Les mesures de flux ne filtrent que `status` : les flux Parked (94) et Pass through (30) restent inclus.
- **Fichiers et lignes :** DICT l.178 ; MAPPING l.111 ; STAR l.151-172 ; DAX l.205-214 ; OPEN l.60 ; PILOT_QC l.167.
- **Résultat AG3 :**
  - le renvoi de DICT pointe vers une règle inexistante ;
  - MAPPING l.111 (« Filtres obligatoires dans les mesures ») est ambigu ;
  - les mesures DAX suivent de fait la recommandation O-18 (tout inclure), qui n'est pas validée ;
  - le risque de double comptage est documenté (PILOT_QC l.167).
- **Statut :** NUANCÉE
- **Criticité :** Modéré
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-18 (P2). Règle provisoire 5B-D06 (11/12/2026, OPEN_QUESTIONS_AND_RISKS §7) : `Parked` et `Pass through` exclus des indicateurs principaux de flux et conservés dans les données ; `Carryover` reste dans les flux engagés provisoires. O-18 reste ouvert.
- **Préalable à l'implémentation :** oui (mesures de flux).
- **Correction recommandée :** trancher O-18, puis aligner DICT, MAPPING, STAR §7 et DAX.
- **Limite de vérification :** effet chiffré non calculé.

#### AG2-007
- **Origine AG2 :** AG2-007 — modéré. Criticité après AG3 : mineur (RECLASSÉE).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** la restriction de C-08 (« VALIDÉE pour la cible uniquement ») ne peut pas être exploitée par une mesure. BRIDGE_CLUSTER_MAPPING n'a que `Mapping_Status` (3 valeurs), `Evidence` (texte libre) et `Plan_Id`.
- **Fichiers et lignes :** MAPPING l.60, l.158 ; STAR l.100 ; DAX l.82-85, l.239-253 ; OPEN l.45.
- **Résultat AG3 :**
  - la restriction est bien perdue dans la table de correspondance ;
  - la conséquence n'existe que si O-10 est rejeté : si le `Cluster PiN` de MPC n'est pas chargé, `PIN Cluster` est vide pour MPC et le croisement financement ↔ cible reste valide.
- **Statut :** RECLASSÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-10 (P2).
- **Préalable à l'implémentation :** oui (avant la table de correspondance).
- **Correction recommandée :** ajouter un attribut de portée (`Valid_For` = TARGET ou ALL) ou documenter le lien avec O-10.
- **Limite de vérification :** aucune simulation.

#### AG2-008
- **Origine AG2 :** AG2-008 — modéré. Criticité après AG3 : modéré (inchangée, conditionnelle à O-15).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** la correspondance FTS pays ↔ FTS global (§6.2) n'a pas de table d'accueil. Les colonnes de BRIDGE_CLUSTER_MAPPING sont `JIAF_Cluster_Key` et `FTS_Cluster_Key`. La chaîne JIAF → pays → global n'est servie par aucune mesure.
- **Fichiers et lignes :** STAR l.100, l.107 ; MAPPING l.129, l.141-189 ; DAX l.239-251.
- **Résultat AG3 :**
  - une table générique (clé de départ, clé d'arrivée, type de correspondance) pourrait porter les deux correspondances ; ce n'est pas le cas de la structure décrite ;
  - les clés sont qualifiées par système en principe (DIM_CLUSTER, `Source_System`), avec l'ambiguïté d'AG2-009 ;
  - la chaîne est représentable conceptuellement en deux passages, mais la relation 1 → 4 de G-12 demande une règle d'agrégation.
- **Effet selon O-15 :**
  - fichier pays seul : §6.2 n'est utile que pour les flux ;
  - fichier global seul : la mesure croisée renverrait un résultat vide, et §6.2 devient indispensable ;
  - les deux fichiers : dépend du système retenu.
- **Statut :** NUANCÉE
- **Criticité :** Modéré
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-15 — tranché le 11/12/2026 (option C) : la correspondance §6.2 n'est pas utilisée dans les analyses v1 ; l'anomalie devient secondaire pour ce périmètre, sans être déclarée résolue.
- **Préalable à l'implémentation :** oui.
- **Correction recommandée :** définir la structure de la correspondance §6.2 après O-15.
- **Limite de vérification :** aucune simulation.

#### AG2-009
- **Origine AG2 :** AG2-009 — modéré. Criticité après AG3 : modéré (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** STAR annonce « ~45 libellés sources » pour DIM_CLUSTER, alors que FACT_FUNDING charge toutes les années (84 libellés pays sur 2000-2026, 21 codes globaux, 11 membres JIAF). Il n'est pas précisé si la clé repose sur le code ou sur le libellé.
- **Fichiers et lignes :** STAR l.63, l.99 ; MAPPING l.129, l.141 ; DICT l.166-167.
- **Résultat AG3 :** « ~45 » correspond probablement au seul périmètre 2026 (environ 14 + 18 + 11 = 43 d'après §6.1 et §6.2). L'incohérence entre la dimension et le fait demeure.
- **Statut :** NUANCÉE
- **Criticité :** Modéré
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-15 — tranché le 11/12/2026 (option C) : FTS_COUNTRY limité aux lignes du plan 1514 pour FACT_FUNDING ; clé et cardinalité de DIM_CLUSTER restent à fixer et à recalculer (anomalie non résolue). Annotation 5F (12/12/2026) : aucune relation DIM_CLUSTER → FACT_FUNDING en v1 (STAR_SCHEMA_DESIGN §5.1) ; usages de DIM_CLUSTER distingués en STAR §4.2 (financement, besoins, flux). Clé et cardinalité toujours à fixer : anomalie non résolue.
- **Préalable à l'implémentation :** oui.
- **Correction recommandée :** fixer la clé (code et système) et la période chargée, puis recalculer la cardinalité.
- **Limite de vérification :** cardinalité réelle non calculée.

#### AG2-010
- **Origine AG2 :** AG2-010 — modéré. Criticité après AG3 : mineur (RECLASSÉE).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** les codes sources `SDnnnnn` sont encore appelés « P-codes », alors que depuis O-02 les P-codes officiels sont `SDN.xxx.xxx` et que `SDnnnnn` correspond à `srcid`.
- **Fichiers et lignes :** COD_AB_AUDIT l.73 ; OPEN l.23, l.110 ; STAR l.42, l.61, l.82, l.84, l.146 ; DICT l.26-28, l.42-43, l.75-76 ; PILOT_QC l.49.
- **Résultat AG3 :** STAR l.82 et l.84 précisent déjà que les colonnes `*_PCode` contiennent les codes sources : le risque est réduit.
- **Statut :** RECLASSÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** renommage des colonnes `*_PCode` (non enregistré dans OPEN) ; risque R-13.
- **Préalable à l'implémentation :** oui (nommage).
- **Correction recommandée :** renommer (par exemple `*_SrcId`) ou annoter chaque document.
- **Limite de vérification :** aucune.

#### AG2-011
- **Origine AG2 :** AG2-011 — modéré. Criticité après AG3 : mineur (RECLASSÉE).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** la représentation cartographique d'Abyei (`XAB`) et de Hala'ib (`XHT`), « à décider » selon l'audit COD-AB, n'est enregistrée dans aucune question O-xx.
- **Fichiers et lignes :** COD_AB_AUDIT l.92 ; OPEN l.22, l.35 ; STAR l.87, l.92.
- **Résultat AG3 :** aucune géométrie n'est utilisable en v1 (DIM_GEOGRAPHY non implémentée, intégration non autorisée) ; le point n'est donc pas bloquant pour la v1.
- **Statut :** RECLASSÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** règle cartographique pour XAB et XHT (non enregistrée). Annotation du 18/12/2026 : arbitrage rendu — option A approuvée par le propriétaire le 18/12/2026 et inscrite dans OPEN_QUESTIONS_AND_RISKS §8 (règle : OPEN §4, point 11 ; STAR_SCHEMA_DESIGN §8, point 10). Le « Résultat AG3 » ci-dessus (« aucune géométrie n'est utilisable en v1 ») décrit l'état du 11/12/2026 : une carte COD-AB des 18 États existe depuis le PBIX v1.7. La signalisation demandée n'y est que partiellement mise en œuvre (OPEN §8). L'anomalie n'est pas déclarée résolue ; statut AG3 inchangé.
- **Préalable à l'implémentation :** non (oui avant toute carte COD-AB).
- **Correction recommandée :** ajouter une question O-xx dédiée dans OPEN.
- **Limite de vérification :** aucune.

#### AG2-012a
- **Origine AG2 :** AG2-012 (avertissements géographiques). Criticité d'origine d'AG2-012 : modéré (anomalie groupée) ; criticité du sous-constat après AG3 : modéré.
- **Ancien identifiant :** correspondance non établie.
- **Constat :** les avertissements à reproduire sur les cartes (non-reconnaissance par l'ONU, frontière Soudan / Soudan du Sud, statut d'Abyei) figurent dans le rapport COD-AB, mais dans aucune règle de conception.
- **Fichiers et lignes :** COD_AB_AUDIT l.21, l.95 ; COD_AB_REQUIRED l.15 ; OPEN l.83-93 ; STAR l.174-183.
- **Résultat AG3 :** confirmé.
- **Statut :** CONFIRMÉE
- **Criticité :** Modéré
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** aucune. Annotation du 18/12/2026 : règle « cartes et avertissements » approuvée par le propriétaire le 18/12/2026 et inscrite, conformément à la correction recommandée, dans OPEN_QUESTIONS_AND_RISKS §4 (point 11) et §8, et dans STAR_SCHEMA_DESIGN §8 (point 10). Mise en œuvre dans le PBIX v1.7 partielle (OPEN §8). AG2-012b reste ouverte. L'anomalie n'est pas déclarée résolue ; statut AG3 inchangé.
- **Préalable à l'implémentation :** non (oui pour publier).
- **Correction recommandée :** ajouter une règle « cartes et avertissements » dans OPEN §4 et STAR §8.
- **Limite de vérification :** textes officiels non consultés.

#### AG2-012b
- **Origine AG2 :** AG2-012 (attribution). Criticité d'origine d'AG2-012 : modéré (anomalie groupée) ; après AG3 : mineur. AG3 indique explicitement « NUANCÉE (modéré → mineur) » ; le statut NUANCÉE attribué par AG3 est conservé.
- **Ancien identifiant :** correspondance non établie.
- **Constat :** la règle d'affichage exige la source et la date, mais pas la licence ni l'attribution.
- **Fichiers et lignes :** OPEN l.81, l.92, l.98 ; STAR l.101 ; DAX l.260-261 ; PILOT_QC l.12-20 ; DICT l.217 ; manifestes (colonne licence).
- **Résultat AG3 :** un mécanisme d'attribution existe (DIM_SOURCE[Licence, Citation], mesures `Source Citation` et `Source Licence`, règle d'affichage de la source). Seule l'obligation explicite d'afficher la licence manque, et la citation à la manière de l'OIM n'est traitée que par S-06.
- **Statut :** NUANCÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** S-06. Annotation 5F (12/12/2026) : DIM_SOURCE est déconnectée en v1 (5B-D01, OPEN_QUESTIONS_AND_RISKS §7) ; `SELECTEDVALUE(DIM_SOURCE[…])` (DAX l.260-262) ne filtre pas automatiquement les faits ; ces mesures ne peuvent pas garantir à elles seules l'affichage de la source à côté de chaque visuel de faits ; une adaptation sera nécessaire avant leur éventuelle implémentation. L'anomalie n'est pas déclarée résolue.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** ajouter la licence à la règle d'affichage.
- **Limite de vérification :** exigences des licences non lues.

#### AG2-012c
- **Origine AG2 :** AG2-012 (conformité juridique). Criticité d'origine d'AG2-012 : modéré (anomalie groupée) ; après AG3 : sans objet (non vérifiable).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** la conformité aux licences CC BY-IGO, CC BY, CC0 et aux conditions d'utilisation de l'OIM n'est pas établie.
- **Fichiers et lignes :** OPEN l.81, l.98 ; manifestes ; PILOT_QC l.12-20 ; COD_AB_AUDIT l.18-21.
- **Résultat AG3 :** non vérifiable ; une consultation des textes officiels est nécessaire. Aucune conclusion juridique n'est donnée.
- **Statut :** NON VÉRIFIABLE
- **Criticité :** Sans objet
- **Preuve :** non résolu
- **Dépendance ou arbitrage :** S-06.
- **Préalable à l'implémentation :** non (oui pour publier).
- **Correction recommandée :** lire les textes officiels avant publication.
- **Limite de vérification :** accès externe et consultation juridique exclus.

#### AG2-013
- **Origine AG2 :** AG2-013 — mineur, probable. Criticité après AG3 : mineur (inchangée) ; preuve abaissée à « non résolu ».
- **Ancien identifiant :** correspondance non établie.
- **Constat :** l'unité IPC « Abyei PCA », rattachée à West Kordofan, pourrait être incluse dans les totaux IPC nationaux et par État, alors que O-02 exclut XAB des agrégations nationales de DIM_GEOGRAPHY. Aucune règle ne le signale.
- **Fichiers et lignes :** OPEN l.35 ; COD_AB_AUDIT l.66 ; DICT l.139 ; PILOT_QC l.131.
- **Résultat AG3 :** non vérifiable, car il faudrait lire les données brutes IPC.
- **Statut :** NON VÉRIFIABLE
- **Criticité :** Mineur
- **Preuve :** non résolu
- **Dépendance ou arbitrage :** dépendance non établie (AG3 n'en indique aucune).
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** préciser que la règle O-02 vise DIM_GEOGRAPHY ; ajouter une note d'interprétation IPC.
- **Limite de vérification :** données brutes exclues.

#### AG2-014
- **Origine AG2 :** AG2-014 — mineur. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** aucune règle pour les valeurs manquantes des flux FTS : 113 `destGlobalClusters` vides, 323 `srcLocations` vides, 97 `budgetYear` vides. Les notions MULTIPLE (flux) et « Multiple clusters/sectors (shared) » (C-15, fichiers agrégés) ne sont pas distinguées.
- **Fichiers et lignes :** DICT l.176, l.179, l.183 ; MAPPING l.112-114, l.165 ; STAR l.119.
- **Résultat AG3 :** confirmé.
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-17.
- **Préalable à l'implémentation :** oui (règle de lecture).
- **Correction recommandée :** définir un membre pour les valeurs non renseignées et distinguer les deux notions « multiple ».
- **Limite de vérification :** comportement des clés vides dans Power BI non testé.

#### AG2-015
- **Origine AG2 :** AG2-015 — mineur. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** DIM_ANALYSIS_SCENARIO compte 21 membres selon STAR, mais 24 selon MAPPING (21 combinaisons IPC et 3 membres génériques). La relation R9 ne la relie qu'aux tables IPC.
- **Fichiers et lignes :** STAR l.102, l.122 ; MAPPING l.132.
- **Résultat AG3 :** confirmé (relecture du texte).
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** aucune.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** retirer les membres génériques ou les relier à leurs tables.
- **Limite de vérification :** aucune.

#### AG2-016
- **Origine AG2 :** AG2-016 — mineur. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** les clés Date_Key (R13) et Plan_Key (R7) de FACT_HUMANITARIAN_NEEDS n'ont pas d'origine dans le mapping.
- **Fichiers et lignes :** STAR l.120, l.126 ; MAPPING l.50-72.
- **Résultat AG3 :** confirmé (relecture du texte).
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** aucune.
- **Préalable à l'implémentation :** oui.
- **Correction recommandée :** documenter ces deux clés (par exemple plan 1514 et date conventionnelle).
- **Limite de vérification :** aucune.

#### AG2-017
- **Origine AG2 :** AG2-017 — mineur. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** DIM_IPC_AREA compte « ~430 » lignes selon STAR, mais 411 zones selon STAR §6, MAPPING et DICT. L'écart n'est pas expliqué.
- **Fichiers et lignes :** STAR l.86, l.146 ; MAPPING l.137 ; DICT l.140.
- **Résultat AG3 :** confirmé (relecture du texte).
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** aucune.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** définir la clé de la dimension et harmoniser le chiffre.
- **Limite de vérification :** cardinalité réelle non calculée.

#### AG2-018
- **Origine AG2 :** AG2-018 — mineur. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** les noms de colonnes diffèrent entre documents :
  - `FACT_NEEDS_SEVERITY[Admin2_PCode]` (DAX) contre `HNO_Admin2_PCode` (STAR) ;
  - `Period_End` (MAPPING) contre `Period_To` (STAR) ;
  - `Origin_Admin1_Key` (MAPPING) contre `Origin_Key` (STAR) ;
  - `FTS_Cluster_Code` / `FTS_GlobalCluster_Code` (MAPPING) contre `FTS_Cluster_Key` (STAR) ;
  - `Cluster_Key` (R6) contre `FTS_Cluster_Key` (faits FTS).
- **Fichiers et lignes :** DAX l.109 ; STAR l.62-64, l.83, l.102, l.118-119 ; MAPPING l.32, l.35, l.81, l.105.
- **Résultat AG3 :** confirmé (relecture du texte).
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** aucune.
- **Préalable à l'implémentation :** oui.
- **Correction recommandée :** fixer un nom unique par colonne, avec STAR comme référence.
- **Limite de vérification :** aucune.

#### AG2-019
- **Origine AG2 :** AG2-019 — mineur. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** quatre mesures reposent sur des tables proposées sans être marquées ⏸ : `Severity Cluster (Max)`, `Localities at Severity 4+`, `PIN Rate (JIAF base) %` et `Check PIN = National API`.
- **Fichiers et lignes :** DAX l.10, l.104-111, l.118-119, l.123-124.
- **Résultat AG3 :** confirmé (relecture du texte).
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** O-06 (P1).
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** compléter le marquage ⏸.
- **Limite de vérification :** aucune.

#### AG2-020
- **Origine AG2 :** AG2-020 — mineur. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie (constat convergent avec la correction de l'audit 01B, qui comptait 19 renvois Q-xx dans MAPPING ; identifiant ANO non démontrable).
- **Constat :** des renvois Q-xx sont obsolètes ou introuvables :
  - 19 renvois Q-xx dans MAPPING ;
  - Q-06 n'a pas d'équivalent O-xx ;
  - Q-03 et Q-16, clôturées par D-03, sont encore marquées ⚠ ;
  - renvois isolés : STAR l.83 (Q-04), DICT l.221 (Q-10), DAX l.255 (Q-25).
- **Fichiers et lignes :** MAPPING l.21, l.44, l.71, l.93 et autres ; STAR l.83 ; DICT l.221 ; DAX l.255.
- **Résultat AG3 :** confirmé (relecture du texte).
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** aucune.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** remplacer les renvois par les identifiants O-xx ou D-xx.
- **Limite de vérification :** aucune.

#### AG2-021
- **Origine AG2 :** AG2-021 — mineur. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** DIM_SOURCE contient 11 fichiers selon MAPPING (RAW_FILES_MANIFEST.csv), mais 11 + 2 fichiers COD-AB selon STAR.
- **Fichiers et lignes :** MAPPING l.131 ; STAR l.101.
- **Résultat AG3 :** confirmé (relecture du texte).
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** aucune.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** citer les deux manifestes dans MAPPING.
- **Limite de vérification :** aucune.

#### AG2-022
- **Origine AG2 :** AG2-022 — mineur, confirmé dans AG2. Criticité après AG3 : mineur (inchangée) ; preuve abaissée à « probable ».
- **Ancien identifiant :** correspondance non établie.
- **Constat :** l'en-tête de DICT v0.3 indique « §1 à §6 inchangés, sauf le statut de S-01 », alors que le titre du §6 a aussi changé.
- **Fichiers et lignes :** DICT l.2, l.4, l.214.
- **Résultat AG3 :** la preuve principale repose sur une copie v0.2 conservée hors du projet ; elle est seulement corroborée par la ligne d'historique de DICT (l.4, « non collectées »). Le niveau de preuve est abaissé.
- **Statut :** NUANCÉE
- **Criticité :** Mineur
- **Preuve :** probable
- **Dépendance ou arbitrage :** aucune.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** mentionner le changement de titre dans l'en-tête.
- **Limite de vérification :** copie de comparaison hors du projet, de provenance non certifiable.

#### AG2-023
- **Origine AG2 :** AG2-023 — mineur. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** des documents historiques ne sont pas marqués comme remplacés :
  - COD_AB_REQUIRED annonce « Aucun fichier n'a été téléchargé » et une destination différente de l'emplacement réel ;
  - PILOT_QC mentionne « 189 dans le COD-AB » et une liaison IPC par les noms, dépassées par O-01 et D-05.
- **Fichiers et lignes :** COD_AB_REQUIRED l.2, l.21, l.25 ; PILOT_QC l.49, l.133.
- **Résultat AG3 :** confirmé (relecture du texte).
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** aucune.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** ajouter un bandeau « document historique, remplacé par… », sans modifier le contenu.
- **Limite de vérification :** aucune.

#### AG2-024a
- **Origine AG2 :** AG2-024 (absences). Criticité d'origine d'AG2-024 : mineur ; après AG3 : mineur.
- **Ancien identifiant :** correspondance non établie.
- **Constat :** README.md, DATA_DICTIONARY.xlsx, DATA_QUALITY_REPORT.md, DATA_SOURCES.xlsx et TRANSFORMATION_LOG.md sont absents. Les dossiers `02_PROCESSED_DATA`, `03_GEOGRAPHIC_DATA`, `01_RAW_DATA/FEWS_NET`, `HDX`, `UNHCR` et `UNICEF` sont vides.
- **Fichiers et lignes :** recherche dans tout le répertoire du projet ; OPEN l.84 et STAR l.175 citent TRANSFORMATION_LOG.md.
- **Résultat AG3 :** absences confirmées. Équivalences possibles :
  - DATA_DICTIONARY.md (même contenu, autre format) ;
  - PILOT_QC_REPORT.md et COD_AB_AUDIT_REPORT.md (autre nom) ;
  - RAW_FILES_MANIFEST.csv et COD_AB_MANIFEST.csv (autre format) ;
  - aucun équivalent pour README.md ni TRANSFORMATION_LOG.md.
- **Statut :** CONFIRMÉE
- **Criticité :** Mineur
- **Preuve :** confirmé
- **Dépendance ou arbitrage :** acter ou non les équivalences.
- **Préalable à l'implémentation :** non (TRANSFORMATION_LOG.md à créer au début de l'implémentation ; README nécessaire avant publication).
- **Correction recommandée :** planifier ces livrables ou acter les équivalences de nom et de format.
- **Limite de vérification :** aucune pour l'absence.

#### AG2-024b
- **Origine AG2 :** AG2-024 (obligation issue du cahier des charges). Criticité d'origine d'AG2-024 : mineur ; après AG3 : sans objet (non vérifiable).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** le caractère obligatoire de ces livrables selon le cahier des charges initial n'est pas établi dans le périmètre actuel.
- **Fichiers et lignes :** aucun ; le cahier des charges n'est pas présent sur disque.
- **Résultat AG3 :** non vérifiable ; le contenu du cahier des charges, connu seulement par l'historique de la conversation, n'est pas utilisé comme preuve.
- **Statut :** NON VÉRIFIABLE
- **Criticité :** Sans objet
- **Preuve :** non résolu
- **Dépendance ou arbitrage :** confirmation de la liste par le propriétaire.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** placer le cahier des charges dans le projet, ou confirmer la liste des livrables attendus.
- **Limite de vérification :** document source indisponible.

#### AG2-025
- **Origine AG2 :** AG2-025 — mineur, non résolu. Criticité après AG3 : mineur (inchangée).
- **Ancien identifiant :** correspondance non établie.
- **Constat :** DICT attribue les valeurs `100` (XAB) et `133` (XHT) à `adm1_srcid` et `adm2_srcid`, alors que le rapport d'audit COD-AB cite `adm0_srcid = 100` pour XAB.
- **Fichiers et lignes :** DICT l.233 ; COD_AB_AUDIT l.61.
- **Résultat AG3 :** non vérifiable, car il faudrait lire le fichier xlsx de référence.
- **Statut :** NON VÉRIFIABLE
- **Criticité :** Mineur
- **Preuve :** non résolu
- **Dépendance ou arbitrage :** aucune.
- **Préalable à l'implémentation :** non.
- **Correction recommandée :** vérifier ce point lors d'une mission autorisée à lire le fichier.
- **Limite de vérification :** données de référence brutes exclues.

### 5.3 Traçabilité des anciens identifiants ANO-01 à ANO-32 (audit 01C)
Seuls la correspondance d'origine, la criticité et le statut de 01C sont connus. Les descriptions et preuves ne sont **pas récupérables**. Aucune ANO n'est déclarée corrigée.

| ANO | Origine (audit) | Criticité 01C | Statut principal 01C | Étiquette cumulable | Correspondance AG2 |
|---|---|---|---|---|---|
| ANO-01 | MAJ-1 (01) | Majeure | Confirmée sans changement | — | correspondance non établie |
| ANO-02 | MAJ-3 (01) | Majeure | Confirmée sans changement (étendue en 01B, dont « DICT l.145 ») | — | correspondance non établie (rapprochement possible avec AG2-003) |
| ANO-03 | MAJ-4 (01) | Modérée | Requalifiée | — | correspondance non établie |
| ANO-04 | MAJ-5 (01) | Modérée | Requalifiée | — | correspondance non établie |
| ANO-05 | mod-1 (01) | Modérée | Confirmée sans changement | — | correspondance non établie |
| ANO-06 | mod-2 (01) | Modérée | Confirmée sans changement | — | correspondance non établie |
| ANO-07 | mod-3 (01) | Modérée | Confirmée sans changement (nuancée en 01B) | — | correspondance non établie |
| ANO-08 | mod-5 (01) | Modérée | Confirmée sans changement | — | correspondance non établie |
| ANO-09 | mod-6 (01) | Modérée | Confirmée sans changement | — | correspondance non établie |
| ANO-10 | mod-8 (01) | Modérée | Confirmée sans changement | — | correspondance non établie |
| ANO-11 | mod-9 (01) | Modérée | Confirmée sans changement | — | correspondance non établie |
| ANO-12 | N-1 (01B) | Modérée | Nouvelle, confirmée | — | correspondance non établie avec un identifiant AG2 actuel. Les informations historiques relatives aux écarts FTS sur les plans 252 et 451 proviennent uniquement de l'historique de conversation et ne sont pas vérifiables dans les documents actuellement présents dans le projet |
| ANO-13 | N-2 (01B) | Modérée | Nouvelle, confirmée | — | correspondance non établie |
| ANO-14 | N-4 (01B) | Modérée | Nouvelle, confirmée | — | correspondance non établie |
| ANO-15 | N-5 (01B) | Modérée | Nouvelle, confirmée | — | correspondance non établie |
| ANO-16 | mod-7 (01) | Mineure | Requalifiée | Partiellement infondée | correspondance non établie |
| ANO-17 | mod-10 (01) | Mineure | Requalifiée | — | correspondance non établie |
| ANO-18 | min-1 (01) | Mineure | Confirmée sans changement (chiffre corrigé en 01B) | — | correspondance non établie |
| ANO-19 | min-2 (01) | Mineure | Confirmée sans changement | — | correspondance non établie |
| ANO-20 | min-3 (01) | Mineure | Confirmée sans changement | — | correspondance non établie |
| ANO-21 | min-4 (01) | Mineure | Confirmée sans changement | — | correspondance non établie |
| ANO-22 | min-5 (01) | Mineure | Confirmée sans changement | — | correspondance non établie |
| ANO-23 | min-6 (01) | Mineure | Confirmée sans changement | — | correspondance non établie |
| ANO-24 | min-7 (01) | Mineure | Confirmée sans changement (élargie en 01B) | — | correspondance non établie |
| ANO-25 | min-8 (01) | Mineure | Partiellement infondée, sans requalification | Partiellement infondée | correspondance non établie |
| ANO-26 | min-9 (01) | Mineure | Confirmée sans changement | — | correspondance non établie |
| ANO-27 | min-10 (01) | Mineure | Confirmée sans changement | — | correspondance non établie |
| ANO-28 | N-3 (01B) | Mineure | Nouvelle, confirmée | — | correspondance non établie |
| ANO-29 | N-6 (01B) | Mineure | Nouvelle, confirmée | — | correspondance non établie |
| ANO-30 | MAJ-2 (01) | Hors total | À confirmer (dépend de O-15) | Partiellement infondée | correspondance non établie (rapprochement possible avec AG2-001a) |
| ANO-31 | mod-4 (01) | Hors total | À confirmer (KEEPFILTERS, non testé) | — | correspondance non établie ; KEEPFILTERS absent du DAX actuel (non retrouvée, non vérifiable) |
| ANO-32 | mod-11 (01) | Hors total | À confirmer (validation des clusters) | — | correspondance non établie |

Décompte 01C conservé :
- 2 majeures, 13 modérées et 14 mineures, soit 29 anomalies certaines, plus 3 à confirmer, soit 32 au total ;
- statuts principaux : 18 confirmées sans changement, 6 nouvelles, 4 requalifiées, 1 partiellement infondée et 3 à confirmer.

---
## §6 — Arbitrages en attente
Aucun des arbitrages ci-dessous n'est approuvé. Les recommandations figurant dans les documents restent des recommandations.

### 6.1 Arbitrages P1 (bloquants pour la v1, selon OPEN)
Note (11/12/2026) : O-15 et O-16 sont **tranchés** (OPEN_QUESTIONS_AND_RISKS §6). Ils restent listés pour la traçabilité. O-06 et O-08 restent en attente. Les anomalies liées ne sont pas résolues du seul fait de ces arbitrages. Note (11/12/2026) : six décisions issues de l'audit correctif 5B sont inscrites dans OPEN_QUESTIONS_AND_RISKS §7 (5B-D01 à 5B-D06). O-14, O-18 et S-06 restent ouverts : seules des règles provisoires ont été retenues. Les anomalies liées ne sont pas résolues du seul fait de ces décisions.

| ID | Objet | Lignes de registre concernées |
|---|---|---|
| O-06 | Tables de besoins proposées (POPULATION_BASE, SEVERITY, NATIONAL) | AG2-019 |
| O-08 | P-codes des États d'origine DTM via la feuille ADMIN1 | (FACT_DISPLACEMENT_ORIGIN) |
| O-15 | Fichier de clusters FTS : global, pays ou les deux. **TRANCHÉ le 11/12/2026 : option C (fichier pays seul, plan 1514)** | AG2-001a, 001b, 008, 009 (toujours ouvertes) |
| O-16 | Affichage de l'écart FTS de 7 315 318 USD. **TRANCHÉ le 11/12/2026 : option A2** | AG2-001b (toujours ouverte) |

### 6.2 Arbitrages P2
| ID | Objet | Lignes de registre concernées |
|---|---|---|
| O-03 | Dénominateurs et couverture IPC | AG2-003 |
| O-07 | Correspondances PROBABLE (C-09, C-10, G-10, G-11) | — |
| O-09 | Membre ABROAD | AG2-005a |
| O-10 | `Cluster PiN` de la feuille MPC | AG2-007 |
| O-13 | Feuille PiN Historical Trend | AG2-005b |
| O-14 | Lignes doubles IPC de niveau État (janvier 2026) (règle provisoire 5B-D05) | AG2-005c |
| O-17 | Flux multi-clusters et bailleur à type multiple | AG2-005d, AG2-014 |
| O-18 | Flux Parked et Pass through (règle provisoire 5B-D06) | AG2-006 |
| O-19 | Chiffres hors plan (125,15 M contre 226,5 M) | AG2-002b |
| O-24 | Indicateurs dérivés 🔶 | AG2-002a |

### 6.3 Arbitrages P3
| ID | Objet | Remarque |
|---|---|---|
| O-20 | Années 2027-2029 et années à 2 plans | Priorité probablement sous-estimée au regard d'AG2-002a et AG2-002b |
| O-22 | Zéros du dépivotage DTM | Ouvert, indépendamment d'AG2-005e (écarté) |
| O-04, O-05, O-11, O-12, O-21, O-23, O-25, O-26 | Voir OPEN | Hors des lignes de ce registre |

### 6.4 Décisions de conception non encore enregistrées dans OPEN
- Validation de DIM_IPC_PHASE (AG2-004b).
- Clé de cluster des lignes PLAN_TOTAL et OFF_PLAN (AG2-001b).
- Année qui filtre les flux (AG2-002b).
- Structure de la correspondance FTS pays ↔ global (AG2-008).
- Attribut de portée de C-08 (AG2-007).
- Clé et période de DIM_CLUSTER (AG2-009).
- Renommage des colonnes `*_PCode` (AG2-010).
- Membre pour les valeurs manquantes des flux (AG2-014).

### 6.5 Questions de publication et de gouvernance
Note (18/12/2026) : la règle cartographique pour Abyei et Hala'ib (AG2-011, option A) et la règle sur les avertissements géographiques (AG2-012a) sont **tranchées** (OPEN_QUESTIONS_AND_RISKS §8). Elles restent listées pour la traçabilité. Les anomalies liées ne sont pas résolues du seul fait de ces arbitrages ; l'affichage de la licence (AG2-012b) reste en attente.

- Règle cartographique pour Abyei et Hala'ib (AG2-011). **TRANCHÉE le 18/12/2026 : option A** (OPEN_QUESTIONS_AND_RISKS §8).
- Avertissements géographiques (AG2-012a) et affichage de la licence (AG2-012b). Avertissements géographiques : **TRANCHÉ le 18/12/2026** (OPEN_QUESTIONS_AND_RISKS §8) ; affichage de la licence (AG2-012b) : en attente.
- Conditions OIM et licences, dont CC BY-IGO (S-06, AG2-012c). Option B retenue pour le PBIX versionné : aucune donnée DTM (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) ; S-06 et A-3 restent ouverts.
- Liste des livrables attendus et équivalences (AG2-024a, AG2-024b).
- Règle de primauté entre documents : OPEN l.2 indique qu'aucune n'est définie.
- Désignation d'un registre de référence des décisions.

---
## §7 — Conditions préalables à l'implémentation
Toute implémentation exige une **autorisation distincte**. Des composants indépendants (par exemple FACT_DISPLACEMENT, sous réserve des préalables du tableau ci-dessous) peuvent éventuellement être étudiés séparément, mais seulement après une telle autorisation.

**Étude séparée de l'IPC.** Un composant IPC indépendant (niveaux national et État) peut éventuellement faire l'objet d'une étude séparée, mais uniquement après vérification de ses dépendances (notamment AG2-003 et AG2-004b, ainsi que O-03 et O-14), de ses règles de qualité et des arbitrages applicables, et après autorisation distincte. Cela ne constitue pas une autorisation d'implémentation.

| Domaine | Conditions |
|---|---|
| Mesures FTS (FACT_FUNDING) | O-15, O-16, O-20 ; AG2-001a, 001b, 002a, 009, 018 |
| Flux (FACT_FUNDING_FLOWS) | O-17, O-18, O-19 ; AG2-002b, 005d, 006, 014 |
| Besoins et IPC | O-06, O-10, O-11, O-03, O-14 ; AG2-003, 004b, 005c, 016, 019 |
| Origine DTM (FACT_DISPLACEMENT_ORIGIN) | Dépendances à examiner, non résolues et non approuvées : O-08 (P1), O-09 (P2), O-22 (P3) ; ligne de registre liée : AG2-005a |
| Géographie | Autorisation distincte d'intégration technique (O-02) ; AG2-010, 018 |
| Croisements besoins ↔ financement | O-07, O-10, O-15 ; AG2-007, 008, 009 |
| Traçabilité | TRANSFORMATION_LOG.md à créer au début de l'implémentation (AG2-024a) |

---
## §8 — Conditions préalables à la publication
| Condition | Nature | Ligne de registre |
|---|---|---|
| Avertissements géographiques (ONU, frontière Soudan / Soudan du Sud, Abyei) sur toute carte | Absence de règle confirmée (11/12/2026) ; règle approuvée le 18/12/2026 (OPEN_QUESTIONS_AND_RISKS §8) ; mise en œuvre dans le PBIX v1.7 partielle | AG2-012a |
| Affichage de la licence et de l'attribution sur les visuels | Mécanisme partiel confirmé ; règle incomplète | AG2-012b |
| Conditions d'utilisation de l'OIM (citation imposée) | Obligation non vérifiée (S-06) | AG2-012c |
| Licences CC BY-IGO (FTS, COD-AB), CC BY, CC0 | Conformité non vérifiée | AG2-012c |
| Règle cartographique pour Abyei et Hala'ib | Arbitrage non enregistré (11/12/2026) ; option A approuvée le 18/12/2026 (OPEN_QUESTIONS_AND_RISKS §8) ; signalisation dans le PBIX v1.7 partielle | AG2-011 |
| README.md | Absence confirmée | AG2-024a |
| Autres livrables (DATA_SOURCES.xlsx, DATA_DICTIONARY.xlsx, DATA_QUALITY_REPORT.md) | Absence confirmée ; obligation non vérifiée | AG2-024a, AG2-024b |

---
## §9 — Verdict consolidé
Verdicts repris d'AUDIT-GLOBAL-03 :
1. **Cohérence documentaire : cohérente sous réserves.** Aucune anomalie bloquante ; une seule majeure (AG2-001a), conditionnelle à O-15.
2. **Implémentation : pas apte globalement en l'état.** Quatre arbitrages P1 sont ouverts, et AG2-001b et AG2-002a doivent être réglés avant les mesures FTS.
3. **Publication : pas apte.** Il manque les avertissements, un README et la vérification des conditions OIM et des licences.

**Limites de ces verdicts :**
- analyse documentaire et DAX statique uniquement ;
- aucune simulation Power BI, aucune lecture des données brutes, aucune consultation juridique ni externe ;
- les preuves des audits 01 et 01B ne sont pas récupérables ;
- quatre lignes sont non vérifiables et deux ne sont que probables.

---
## §10 — Historique de maintenance
À compléter lors des décisions et corrections futures, chacune exigeant une autorisation explicite du propriétaire. Aucune ligne n'était préremplie avant l'inscription documentaire des décisions 5B-D01 à 5B-D06 (mission 5D, 11/12/2026) ; les lignes ci-dessous ont été ajoutées sur autorisation explicite du propriétaire.

| Date | Identifiant concerné | Décision du propriétaire | Autorisation reçue | Document modifié | Preuve de validation | Statut final |
|---|---|---|---|---|---|---|
| 11/12/2026 | 5B-D01 | DIM_SOURCE, table de référence déconnectée | Mission 5D (GO du propriétaire du 11/12/2026) | OPEN, STAR, MAPPING, DAX (avertissement), VISUAL, registre | OPEN_QUESTIONS_AND_RISKS.md §7 (SHA-256 après 5D : a25c5426b21a926100de73ed3f664b2c92f6abf16599e837c56a2c99cfbebaf9) | Inscrite ; questions et anomalies liées non résolues |
| 11/12/2026 | 5B-D02 | R7, R8, R9 (numérotation de l'étape 5 : DIM_DATE → FACT_DISPLACEMENT[Snapshot_Date], DIM_DATE → FACT_FUNDING_FLOWS[date], DIM_YEAR → FACT_FUNDING[Year]) en attente ; aucune DIM_DATE ni DIM_YEAR en v1 | Mission 5D (GO du propriétaire du 11/12/2026) | OPEN, STAR, MAPPING, VISUAL | OPEN_QUESTIONS_AND_RISKS.md §7 (SHA-256 après 5D : a25c5426b21a926100de73ed3f664b2c92f6abf16599e837c56a2c99cfbebaf9) | Inscrite ; questions et anomalies liées non résolues |
| 11/12/2026 | 5B-D03 | Variante A : `Cluster_Sheet` dans FACT_HUMANITARIAN_NEEDS | Mission 5D (GO du propriétaire du 11/12/2026) | OPEN, STAR, MAPPING, DAX (avertissement) | OPEN_QUESTIONS_AND_RISKS.md §7 (SHA-256 après 5D : a25c5426b21a926100de73ed3f664b2c92f6abf16599e837c56a2c99cfbebaf9) | Inscrite ; questions et anomalies liées non résolues |
| 11/12/2026 | 5B-D04 | Option B : aucune donnée DTM dans le PBIX versionné ; « En attente (S-06) » | Mission 5D (GO du propriétaire du 11/12/2026) | OPEN, DAX (avertissement), VISUAL, registre | OPEN_QUESTIONS_AND_RISKS.md §7 (SHA-256 après 5D : a25c5426b21a926100de73ed3f664b2c92f6abf16599e837c56a2c99cfbebaf9) | Inscrite ; questions et anomalies liées non résolues |
| 11/12/2026 | 5B-D05 | IPC par État : valeur vide en cas d'ambiguïté (provisoire, O-14) | Mission 5D (GO du propriétaire du 11/12/2026) | OPEN, STAR, registre | OPEN_QUESTIONS_AND_RISKS.md §7 (SHA-256 après 5D : a25c5426b21a926100de73ed3f664b2c92f6abf16599e837c56a2c99cfbebaf9) | Inscrite ; questions et anomalies liées non résolues |
| 11/12/2026 | 5B-D06 | Flux `Parked` et `Pass through` exclus des indicateurs principaux ; `Carryover` conservé (provisoire, O-18) | Mission 5D (GO du propriétaire du 11/12/2026) | OPEN, STAR, MAPPING, DICT, DAX (avertissement), VISUAL, registre | OPEN_QUESTIONS_AND_RISKS.md §7 (SHA-256 après 5D : a25c5426b21a926100de73ed3f664b2c92f6abf16599e837c56a2c99cfbebaf9) | Inscrite ; questions et anomalies liées non résolues |
| 12/12/2026 | E-01 à E-06 (audit 5E) ; relation DIM_CLUSTER → FACT_FUNDING | Corrections documentaires E-01 à E-06 ; inscription de l'exclusion de toute relation DIM_CLUSTER → FACT_FUNDING en v1 (décision de conception de l'étape 5) ; classement de deux mesures DAX « non implémentables en l'état » | Mission 5F (GO du propriétaire du 12/12/2026) | OPEN, STAR, MAPPING, DAX (documentation seulement), VISUAL, registre | Empreintes avant et après consignées dans le rapport de mission 5F | Corrections inscrites ; D-07 est validée (OPEN §1) ; les correspondances de clusters classées PROBABLE (O-07) ou NON RÉSOLUE, O-17, AG2-009, AG2-012b et les anomalies liées restent ouvertes (formulation corrigée en mission 5H, 12/12/2026) |
| 12/12/2026 | G-01 à G-07 (audit 5G) | Régularisation ciblée : formulations sur D-07 corrigées ; mesure combinée payé + engagé non retenue pour les indicateurs principaux v1 ; modèle v1 réellement préparé documenté (STAR_SCHEMA_DESIGN §10) ; proposition de correspondance `Scenario_Key` formalisée sans modification des données (STAR §10.4) ; relations identifiées par tables et colonnes ; précision DTM sur les populations de référence ; statut « non prête à implémenter » de la proposition DAX | Mission 5H (GO du propriétaire du 12/12/2026) | OPEN, STAR, DAX (documentation seulement), VISUAL, registre | Empreintes avant et après consignées dans le rapport de mission 5H | Régularisation inscrite ; `Scenario_Key` non créée (prérequis non satisfait) ; O-07 (correspondances PROBABLE ou NON RÉSOLUE), O-17, O-18, S-06, AG2-002a, AG2-009, AG2-012b et les anomalies liées restent ouverts |
| 18/12/2026 | AG2-011 ; AG2-012a | AG2-011 : option A — Abyei et Hala'ib non représentés sur la carte v1.7, exclus de DIM_GEOGRAPHY et des agrégations nationales (O-02), absence signalée, statut territorial non résolu, aucune géométrie ni valeur ajoutée. AG2-012a : avertissement lisible reprenant fidèlement les avertissements COD-AB sur chaque carte concernée ; provenance, exclusions et limites sur la page Sources et méthodologie ; licence selon AG2-012b | Mission de gouvernance cartographique (GO du propriétaire du 18/12/2026) | OPEN, STAR, registre | OPEN_QUESTIONS_AND_RISKS.md §8 (SHA-256 après la mission : 1d68ee9e058a95fce0b685b7f7166df54f5a39d26427abc85c40f0633976bb7d) | Inscrites ; AG2-011 et AG2-012a non déclarées résolues (statuts AG3 inchangés) ; AG2-012b inchangée ; mise en œuvre v1.7 partielle |
