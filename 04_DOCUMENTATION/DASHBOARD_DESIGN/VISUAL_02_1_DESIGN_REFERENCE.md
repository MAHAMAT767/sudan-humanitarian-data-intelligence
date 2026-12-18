# VISUAL-02.1 — Référence provisoire de conception

**Statut : RÉFÉRENCE PROVISOIRE DE CONCEPTION** (statut documentaire inscrit sur instruction du propriétaire, missions VISUAL-05 et VISUAL-06 ; voir §16)

**Nature :** proposition conceptuelle, non spécification d'implémentation validée.

**Portée :** architecture en cinq pages, gabarit, navigation, statuts des visuels, règles d'affichage et exigences méthodologiques.

**Limite impérative :** ce document ne vaut ni autorisation d'intégration des données, ni autorisation d'implémentation Power BI, ni approbation d'arbitrage.

> **Note :** les arbitrages ouverts (§13) et les preuves manquantes (§17) restent à traiter. Aucun d'eux n'est résolu par ce document.

Projet : Sudan Humanitarian Data Intelligence. Document créé le 11 décembre 2026 (mission VISUAL-06). Il transcrit la proposition VISUAL-02.1 présentée dans l'historique de conversation du 11/12/2026. Dépendances O-15 et O-16 actualisées le 11/12/2026 (mission DOC-O15-O16-01).

**Numérotation :** les sections sont numérotées de 1 à 17. Elles correspondent aux sections §0 à §9 de la proposition d'origine, suivies de ses rubriques finales. Les renvois internes ont été adaptés à cette numérotation. Correspondance des sections : §0 → 1, §1 → 2, §2 → 3, §3 → 4, §4 → 5, §5 → 6, §6 → 7, §7 → 8, §8 → 9, §9 → 10.

Partout, `[valeur]` désigne un emplacement de donnée. Aucune valeur n'est fournie comme résultat.

## Historique des versions
| Référence | Description | Statut |
|---|---|---|
| VISUAL-01 | Première proposition de conception | Historique non disponible dans le dépôt |
| VISUAL-02 | Proposition consolidée initiale | Historique non disponible dans le dépôt |
| VISUAL-02.1 | Consolidation des corrections C1 à C6 ; dépendances O-15 et O-16 actualisées le 11/12/2026 ; renvois aux décisions 5B-D01, 5B-D02, 5B-D04 et 5B-D06 (OPEN_QUESTIONS_AND_RISKS §7) ajoutés le 11/12/2026, sans changement de statut ; mentions 5B-D04 harmonisées le 12/12/2026 (mission 5F), sans changement de statut ; précisions populations de référence et mesure combinée payé + engagé ajoutées le 12/12/2026 (mission 5H), sans changement de statut | Référence provisoire de conception |

---
## 1. Statuts des visuels
| Statut | Sens |
|---|---|
| **CONCEPTION AUTORISÉE** | Définition et mise en page stables, sans arbitrage ouvert qui les bloque. **Cela ne vaut pas « intégration autorisée » :** aucune intégration de données n'est autorisée à ce jour (D-01, O-02, aucun GO d'intégration) |
| **PROTOTYPE FICTIF UNIQUEMENT** | Peut figurer dans la maquette avec des valeurs fictives, mais sa définition dépend de préalables non levés |
| **EN ATTENTE D'ARBITRAGE** | Emplacement réservé avec la mention « En attente de validation » |
| **EXCLU DE LA VERSION 1** | Ne figure pas dans la v1 |

## 2. Gabarit commun (1280 × 720 px) · CONCEPTION AUTORISÉE
- **Navigation latérale (200 px, `#0B2545`) :** 5 boutons de page, puis en pied « Maquette — valeurs fictives, non publiables » et la version.
- **En-tête (64 px) :** titre, sous-titre et **étiquettes de date de référence par source** (voir §8). Badge permanent « Maquette ».
- **Bande de filtres (48 px) :** filtres propres à la page, sans synchronisation entre pages de sources différentes.
- **Contenu :** grille de 12 colonnes, marges de 16 px, gouttières de 12 px.
- **Bandeau de pied (40 px) :** source, date de référence, licence et lien vers la méthodologie. **Sur une page qui combine plusieurs sources, ce bandeau ne s'appuie pas sur `SELECTEDVALUE`** ; il indique « Sources multiples — voir chaque visuel et la page Méthodologie » (C4).
- **Typographie :** Segoe UI. Titres 20 pt, chiffres des indicateurs 28 pt, étiquettes 10-11 pt, notes 9 pt.

## 3. Page 1 — Situation humanitaire
Sous-titre : « Indicateurs clés par source. Les populations de sources différentes ne sont pas comparables. »

| Visuel | Statut | Source, licence et date de référence affichées sur le visuel (C4, C1) | Conditions |
|---|---|---|---|
| Bandeau photographique | CONCEPTION AUTORISÉE | Crédit et licence de la photo | Image réelle seulement après vérification de la licence et du crédit |
| Carte « Personnes dans le besoin (intersectoriel) » | CONCEPTION AUTORISÉE | OCHA HNRP 2026 · CC BY · « Planification 2026 » | AG2-016 avant toute implémentation |
| Carte « Personnes ciblées (intersectoriel) » | CONCEPTION AUTORISÉE | idem | idem |
| Emplacement « Financement du plan HNRP 2026 » | EN ATTENTE D'ARBITRAGE | OCHA FTS · CC BY-IGO · libellé prudent « Montant funding — fichier besoins/financement FTS » (O-16) | O-15 et O-16 tranchés le 11/12/2026. Valeur de référence documentée : 1 463 150 610 USD. Conditions restantes : unicité du plan et de l'année dans la mesure (AG2-002a), isolement de PLAN_TOTAL, clé de cluster des lignes de plan (AG2-001b), O-20 |
| Carte « Déplacés internes (DTM) » | CONCEPTION AUTORISÉE | OIM DTM · CC BY, conditions OIM à vérifier (S-06) · « au 27/10/2026 » | Carte séparée de celle des retournés. PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Carte « Retournés (DTM) » | CONCEPTION AUTORISÉE | idem | Total des retournés ; aucun total avec les déplacés. PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Carte « Personnes en phase IPC 3+ » | PROTOTYPE FICTIF UNIQUEMENT | IPC · CC0 · « [cycle – période] (PROJECTION) ou (observation) » | AG2-003 et AG2-004b ; scénario par défaut non décidé |
| Tableau « Populations de référence » | EN ATTENTE D'ARBITRAGE | Une source par ligne | O-06. Les éventuelles populations de référence issues de la DTM ne sont pas affichées dans le PBIX versionné v1 ; les vues DTM restent « En attente (S-06) » (S-06, 5B-D04, OPEN_QUESTIONS_AND_RISKS §7). Ce tableau n'autorise pas la réintroduction de données DTM, même agrégées ; toute évolution exige une décision et une autorisation distinctes |
| Carte géographique | EN ATTENTE D'ARBITRAGE | — | Intégration non autorisée ; AG2-011, AG2-012a |
| Carte « Déplacés + retournés » | EXCLU DE LA VERSION 1 | — | DAX l.66 |

**Bandeau de pied :** « Sources multiples — voir chaque carte et la page Méthodologie » (C4).

## 4. Page 2 — Déplacements (OIM DTM)
Sous-titre : « OIM DTM, instantané n° 11 — données au 27/10/2026 — estimations préliminaires de l'OIM ». Source : OIM DTM, CC BY, conditions de l'OIM à vérifier (S-06). **PBIX versionné (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) :** aucune donnée DTM (ni par localité, ni agrégée par État, ni totaux nationaux) ; la page affiche « En attente (S-06) ». Les visuels DTM de cette page restent documentés comme conception, sans être alimentés dans ce PBIX. S-06 et A-3 restent ouverts.

| Visuel | Statut | Conditions |
|---|---|---|
| Bloc **Déplacés** : déplacés, ménages, déplacés non soudanais | CONCEPTION AUTORISÉE | Bleu `#1F6FB2`. PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Bloc **Retournés** : total des retournés, ménages | CONCEPTION AUTORISÉE | Bleu moyen `#4A90C8`, séparé du bloc déplacés. PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Ligne « dont retours de l'étranger » sous le total | EN ATTENTE D'ARBITRAGE | O-09. C'est une composante du total (DICT l.47-49) ; jamais réadditionnée ni affichée au même niveau que le total. PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Ligne « dont retours d'un déplacement interne » | EN ATTENTE D'ARBITRAGE | O-09 et **O-08 (dépendance probable, à confirmer)** (C3). PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Barres « Déplacés par État de déplacement » | CONCEPTION AUTORISÉE | Info-bulle avec le code source DTM (AG2-010). PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Barres « Retournés par État de retour » | CONCEPTION AUTORISÉE | Échelle séparée de celle des déplacés. PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| « Déplacés par État d'origine » | EN ATTENTE D'ARBITRAGE | O-08 (P1), O-09, O-22. PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Tableau des localités | CONCEPTION AUTORISÉE | Colonnes : localité, État, code source DTM, déplacés, ménages. PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Indicateurs dérivés (part nationale, personnes par ménage, % de retours de l'étranger) | EN ATTENTE D'ARBITRAGE | O-24. PBIX versionné : données DTM exclues (par localité, agrégées par État et totaux nationaux) ; affichage « En attente (S-06) » (5B-D04, OPEN_QUESTIONS_AND_RISKS §7) |
| Tendance temporelle | EXCLU DE LA VERSION 1 | Instantané unique (R-02, O-26) |

**Filtres :** État et localité DTM, propres à la page. L'analyse détaillée va de l'État vers les localités, en restant dans la DTM.

## 5. Page 3 — Insécurité alimentaire (IPC) · prototype dans son ensemble
Sous-titre dynamique : « [cycle] – [période de validité] – [niveau] – (PROJECTION) ou (observation) ». Source : IPC, CC0.

| Visuel | Statut | Conditions |
|---|---|---|
| Sélecteur de scénario (cycle × période), choix unique obligatoire | PROTOTYPE FICTIF UNIQUEMENT | Pas d'option « tout sélectionner » |
| Sélecteur de niveau (National / État), choix unique, **réservé aux cartes indicateurs et aux barres de phases** | PROTOTYPE FICTIF UNIQUEMENT | Ne pilote pas le graphique par État (C5) |
| Cartes phase 3+, 4 et 5 (effectifs) | PROTOTYPE FICTIF UNIQUEMENT | AG2-003, AG2-004b |
| Barres empilées des phases 1 à 5 (effectifs) | PROTOTYPE FICTIF UNIQUEMENT | Un scénario, un niveau, phases additives seulement |
| Encadré de couverture | PROTOTYPE FICTIF UNIQUEMENT | **O-03** (C5). Contenu non défini dans les documents |
| Barres « Phase 3+ par État », **niveau fixé sur État** dans le visuel | PROTOTYPE FICTIF UNIQUEMENT | Indépendantes du sélecteur de niveau (C5) ; libellés tels que publiés (O-04) |
| Niveau État pour le cycle de janvier 2026 | EN ATTENTE D'ARBITRAGE | O-14 |
| Tableau de consultation des zones | PROTOTYPE FICTIF UNIQUEMENT | Ni carte ni total (D-05) |
| Pourcentages IPC | EXCLU DE LA VERSION 1 | D-06, O-03 |
| Courbe d'évolution entre cycles | EXCLU DE LA VERSION 1 | DAX l.180 |
| Carte des zones | EXCLU DE LA VERSION 1 | D-05 |

**Mentions obligatoires sur chaque visuel IPC :**
- le scénario et la période de validité ;
- le niveau géographique ;
- la mention observation ou projection ;
- la règle de couverture ;
- « Ces chiffres ne sont pas comparables d'un cycle à l'autre ni entre périodes de validité ».

AG2-003 et AG2-004b ne sont **pas** considérés comme résolus.

## 6. Page 4 — Financement humanitaire (OCHA FTS)
Sous-titre : « OCHA FTS — instantané au 08/12/2026, base mise à jour en continu ». Source : OCHA FTS, CC BY-IGO.

**Zone A, plan :** sélecteurs de plan et d'année à choix unique. Ils sont nécessaires mais ne suffisent pas.

| Visuel | Statut | Conditions |
|---|---|---|
| Carte « Besoins du plan » | PROTOTYPE FICTIF UNIQUEMENT | AG2-002a, O-20 |
| Carte « Financement du plan » | EN ATTENTE D'ARBITRAGE | Libellé prudent « Montant funding — fichier besoins/financement FTS », référence 1 463 150 610 USD (O-16). Conditions restantes : O-20 ; AG2-001b, 002a. O-15 et O-16 tranchés ; AG2-001a non résolu, risque entre systèmes écarté pour FACT_FUNDING par O-15 |
| Cartes « % financé » et « écart de financement » | EN ATTENTE D'ARBITRAGE | O-24 |
| Barres « Financement par cluster » | EN ATTENTE D'ARBITRAGE | Fichier pays, plan 1514, 14 lignes ; total confirmé 1 470 465 928 USD (O-16-CTRL-01), dont « Not specified » 130 504 834 et « Multiple clusters/sectors (shared) » 21 431 970, inclus dans le total même s'ils sont affichés à part ; règle d'affichage de ces deux catégories à définir (C-15 NON RÉSOLUE) ; note « total ≠ montant de référence du plan ». Conditions restantes : AG2-001b, 009 |

**Zone B, hors plan, séparée de la zone A :**

| Visuel | Statut | Conditions |
|---|---|---|
| Emplacement « Financement hors plan » | EN ATTENTE D'ARBITRAGE | **O-19** (C2). N'est pas piloté par le sélecteur de plan. Sa règle de filtrage n'est pas définie : aucun document approuvé n'en fixe une |

**Zone C, flux :**

| Visuel | Statut | Conditions |
|---|---|---|
| Barres « Principaux bailleurs » (payé, engagé) | EN ATTENTE D'ARBITRAGE | O-18. Règle provisoire 5B-D06 : indicateurs principaux hors `Parked` et `Pass through` ; `Carryover` reste dans les flux engagés |
| Répartition par statut (payé, engagé ; annoncé à part) | EN ATTENTE D'ARBITRAGE | O-18. Règle provisoire 5B-D06 : indicateurs principaux hors `Parked` et `Pass through` ; `Carryover` reste dans les flux engagés. Payé et engagé restent des indicateurs séparés : la mesure combinée payé + engagé n'est pas retenue (OPEN_QUESTIONS_AND_RISKS §4 point 7) |
| Colonnes mensuelles par **date du flux** | EN ATTENTE D'ARBITRAGE | O-18, O-19, O-20 ; AG2-002b. Relation DIM_DATE → `FACT_FUNDING_FLOWS[date]` (R8 de l'étape 5) en attente (5B-D02) ; règle provisoire 5B-D06 |
| Flux multi-clusters | EN ATTENTE D'ARBITRAGE | O-17 |

**Zone D, croisement et exclusions :**

| Visuel | Statut | Conditions |
|---|---|---|
| Croisement besoins ↔ financement | EN ATTENTE D'ARBITRAGE | O-07, O-10 ; AG2-007. Correspondance §6.1 sur les clusters pays (O-15 tranché) ; AG2-008 secondaire en v1 |
| Financement par personne dans le besoin | EXCLU DE LA VERSION 1 | O-23 |

**Garde-fous de conception FTS** (exigences, pas des mesures) :
1. résultat vide accompagné d'un message si plus d'un plan ou d'une année est visible ;
2. contrôle de l'unicité du plan et de l'année à l'intérieur de la mesure ; signalement des années comptant deux plans (2007, 2014) ;
3. isolement explicite de PLAN_TOTAL, OFF_PLAN et PLAN_CLUSTER ; valeur de cluster définie pour les lignes de plan (AG2-001b) ;
4. un seul système de clusters par mesure : clusters pays pour FACT_FUNDING, clusters globaux pour les flux (O-15, option C) ; jamais additionnés (AG2-001a non résolu) ;
5. payé, engagé et annoncé toujours distincts ; les annonces ne sont jamais comptées comme financement ;
6. flux multi-clusters exclus des comparaisons (D-07) ; affectation à un membre MULTIPLE selon O-17 ;
7. **(C6) aucun filtre de cluster commun aux visuels des flux et aux visuels de FACT_FUNDING.** Les flux utilisent les clusters globaux (MAPPING l.114), alors que FACT_FUNDING utilise les clusters pays du plan 1514 (O-15, option C).

## 7. Page 5 — Méthodologie et sources
| Bloc | Statut | Contenu |
|---|---|---|
| A. Métadonnées du modèle (DIM_SOURCE, champs conçus) | CONCEPTION AUTORISÉE | Organisation, jeu de données, fichier, licence, date de modification HDX, date de récupération, citation (STAR l.101). Périmètre de 11 ou 13 fichiers à harmoniser (AG2-021). DIM_SOURCE : table de référence déconnectée en v1 (5B-D01) |
| B. Tableau des trois dates par source | CONCEPTION AUTORISÉE pour la structure | Voir §8. La source technique de la date de référence dans le modèle est **non définie** |
| C. Contrôle documentaire (empreintes) | CONCEPTION AUTORISÉE, sous forme de référence | Renvoi à `RAW_FILES_MANIFEST.csv` et `COD_AB_MANIFEST.csv` (colonnes `sha256_at_source`, `sha256_local`), présenté comme une information de contrôle distincte des métadonnées du modèle |
| Affichage du SHA-256 depuis DIM_SOURCE | EN ATTENTE D'ARBITRAGE | Prévu par STAR l.101 et MAPPING l.131, absent du dictionnaire, non implémenté |
| D. Glossaire des populations | CONCEPTION AUTORISÉE | DICT §5 |
| E. Écart FTS | CONCEPTION AUTORISÉE | Règle O-16 (option A2) : écart de 7 315 318 USD (1 470 465 928 − 1 463 150 610), différence entre deux mesures issues de leurs sources respectives ; ni indicateur de performance, ni déficit, ni erreur de source ; aucune correction ; même périmètre de lignes que la ventilation. Définition FTS de `funding` et cause de l'écart à confirmer (S-04) |
| F. Avertissements géographiques | EN ATTENTE D'ARBITRAGE | AG2-012a |
| G. Licences et citations | EN ATTENTE D'ARBITRAGE | S-06, AG2-012c |
| H. Limites générales | CONCEPTION AUTORISÉE | Instantané DTM unique ; couverture IPC partielle ; projections et observations ; aucune donnée sur les personnes atteintes |

## 8. Règles de présentation des dates, sources et licences (C1, C4)
**Trois dates distinctes, à ne jamais confondre :**

| Source | Date de référence des données (utilisée dans les étiquettes « au… ») | Date de modification HDX | Date de récupération |
|---|---|---|---|
| OIM DTM | 27/10/2026 (DICT l.12) | 19/11/2026 (manifeste) | 08/12/2026 (manifeste) |
| HNRP / HNO / JIAF | « Planification 2026 » : aucune date ponctuelle documentée | 13/02/2026 (API), 03/03/2026 (JIAF), 17/05/2026 (caseload) | 08/12/2026 |
| IPC | Cycle et période de validité du scénario affiché | 05/10/2026 | 08/12/2026 |
| OCHA FTS | Instantané au 08/12/2026 (DICT l.148, PILOT_QC D3) | 08/12/2026 | 08/12/2026 |

**Règles :**
- Les étiquettes « au [date] » affichent **uniquement la date de référence**. `Source As-Of` renvoie à `HDX_Last_Modified` (DAX l.262) et n'est donc **jamais** utilisé comme date de référence.
- Pour la FTS, la date de référence documentée coïncide avec la date de modification HDX. Les deux notions restent distinctes.
- La source technique de la date de référence dans le modèle est **non définie** tant qu'aucun arbitrage ne l'a fixée.
- **Licences :** DTM en CC BY, avec les conditions de l'OIM à vérifier ; HNO et JIAF en CC BY ; IPC en CC0 ; FTS en CC BY-IGO.
  - Pages mono-source : la licence figure dans le bandeau.
  - Page 1 : la licence figure sur chaque carte (C4).
- Les projections IPC portent « (PROJECTION) » dans le titre. Toute valeur fictive est étiquetée « Valeur fictive — maquette ».

## 9. Palette
| Rôle | HEX |
|---|---|
| Bleu nuit (navigation, titres) | `#0B2545` |
| Bleu marine secondaire | `#13315C` |
| Bleu des données (principal) | `#1F6FB2` |
| Bleu moyen (seconde série) | `#4A90C8` |
| Bleu clair (troisième série, projections) | `#8DBFE6` |
| Bleu très clair (fonds) | `#EEF4FA` |
| Blanc | `#FFFFFF` |
| Texte | `#3D4852` |
| Texte secondaire | `#8A94A6` |
| Bordures | `#D9E2EC` |
| Orange d'alerte (icônes et bordures) | `#E07A1F` |
| Orange pour le texte d'alerte | `#B35A00` |
| Fond « En attente de validation » | `#FCEBD9` |

**Note de provenance :** les codes HEX sont ceux de VISUAL-02.1. Dans VISUAL-02.1, la palette tenait en une liste abrégée qui ne nommait que les rôles « bleu nuit », « texte », « texte secondaire », « bordures », « orange (icônes et bordures) », « texte d'alerte » et « fond En attente ». Les autres libellés de rôle de ce tableau, ainsi que les précisions entre parenthèses, ont été repris de VISUAL-02 §5, et non directement de VISUAL-02.1.

Deux points restent ouverts : les contrastes WCAG n'ont pas été mesurés, et le choix pour les phases IPC (échelle officielle, à vérifier, ou dégradé bleu) n'est pas fait.

## 10. Avertissements méthodologiques
- Déplacés et retournés ne sont jamais additionnés. Les retours de l'étranger sont inclus dans le total des retournés.
- Les populations de sources différentes ne sont ni comparables ni additionnables (D-02).
- Seul le PIN intersectoriel est un total.
- IPC : effectifs, un scénario et un niveau ; aucune comparaison entre cycles ou périodes de validité.
- FTS :
  - le total du plan est différent de la somme des clusters ;
  - plan, hors plan et flux ne sont jamais additionnés ;
  - les annonces ne sont pas des financements ;
  - il s'agit d'un instantané.
- Aucune carte avant validation des règles géographiques.

## 11. Traçabilité des corrections C1 à C6
| # | Traitement dans VISUAL-02.1 | Emplacement (numérotation du présent document) |
|---|---|---|
| C1 | Trois dates distinguées par source ; étiquettes « au » limitées à la date de référence ; `Source As-Of` écarté ; source technique déclarée non définie | §7 bloc B, §8 |
| C2 | « Financement hors plan » déplacé dans une zone séparée, non piloté par le sélecteur de plan, EN ATTENTE (O-19) ; aucune règle de filtrage inventée, car aucun document approuvé n'en fixe | §6, zone B |
| C3 | O-08 ajouté à côté de O-09, avec la mention « dépendance probable, à confirmer » | §4 |
| C4 | Source et licence sur chaque carte de la page 1 ; pas de bandeau fondé sur `SELECTEDVALUE` pour une page multi-source | §2, §3, §8 |
| C5 | Niveau fixé sur État pour les barres « Phase 3+ par État », indépendamment du sélecteur ; O-03 ajouté à l'encadré de couverture ; restrictions IPC conservées | §5 |
| C6 | Garde-fou 7 : aucun filtre de cluster commun entre les flux et FACT_FUNDING ; dépendances O-15 et O-16 rappelées | §6 |

## 12. Vérifications transversales
| Vérification | Résultat |
|---|---|
| Architecture en cinq pages | ✅ |
| Quatre statuts de visuel | ✅, avec la précision qu'une conception autorisée n'est pas une intégration autorisée |
| Distinction entre conception, prototype et implémentation | ✅ |
| Garde-fous FTS | ✅ (6 repris, plus le 7e ajouté par C6) |
| Aucun indicateur en attente présenté comme validé | ✅ |
| Réserves AG2 et AG3 conservées | ✅ |
| Aucune recommandation transformée en arbitrage | ✅ |
| Aucune intégration de données autorisée | ✅ |

## 13. Dépendances et réserves restantes (non résolues)
| Arbitrage | Visuels concernés |
|---|---|
| O-03 | Encadré de couverture IPC, pourcentages IPC |
| O-06 | Populations de référence |
| O-08 | Origine DTM ; retours internes (probable) |
| O-09 | Détail des retours |
| O-14 | IPC niveau État, janvier 2026 |
| O-15, O-16 (tranchés le 11/12/2026) | Fixent la source de la ventilation par cluster (fichier pays, plan 1514) et la règle d'affichage de l'écart (A2). Restent ouverts pour ces visuels : AG2-001b, AG2-002a, AG2-009, O-20, règle d'affichage des catégories C-15 |
| O-17 | Flux multi-clusters |
| O-18 | Bailleurs, statuts, flux mensuels |
| O-19 | Hors plan ; sens de la date des flux |
| O-20 | Filtres de plan et d'année par défaut |
| O-22 | Origine DTM |
| O-24 | Indicateurs dérivés |

S'y ajoutent :
- **préalables du registre :** AG2-003, AG2-004b, AG2-016, AG2-021 ;
- **publication :** S-06, AG2-011, AG2-012a et AG2-012c ;
- **choix non tranchés :** scénario IPC par défaut en page 1, source technique de la date de référence.

## 14. Éléments stables au niveau de la conception
- le gabarit, la navigation et le badge de maquette ;
- La palette, sous réserve de la vérification des contrastes WCAG et de l'arbitrage restant sur le choix entre l'échelle officielle IPC et un dégradé bleu pour les phases IPC.
- les quatre statuts ;
- la règle « une page, une géographie source » ;
- la règle des trois dates ;
- l'affichage des licences par carte en page 1 ;
- en page 1, les cartes PIN et cible intersectorielles et les cartes DTM (PBIX versionné : données DTM exclues, par localité, agrégées par État et totaux nationaux ; « En attente (S-06) », 5B-D04) ;
- en page 2, les totaux et les vues par État, le tableau des localités et la règle « dont… » (PBIX versionné : données DTM exclues, par localité, agrégées par État et totaux nationaux ; « En attente (S-06) », 5B-D04) ;
- les règles et mentions de la page IPC, au statut de prototype ;
- les sept garde-fous FTS, en tant qu'exigences ;
- en page 5, les blocs A, B (structure), C, D, E (règle O-16) et H.

## 15. Éléments bloqués
- tout le financement, hors la carte prototype des besoins du plan ;
- le hors plan ;
- les flux ;
- le croisement besoins ↔ financement ;
- l'origine DTM et le détail des retours ;
- les indicateurs dérivés ;
- les populations de référence ;
- l'IPC niveau État pour janvier 2026 ;
- les cartes géographiques ;
- l'affichage du SHA-256 depuis le modèle ;
- l'implémentation de l'affichage de l'écart FTS (règle tranchée par O-16) ;
- les avertissements et les licences définitives ;
- **toute intégration de données et toute opération Power BI.**

## 16. Verdict et statut
**Verdict :** VISUAL-02.1 intègre les six corrections C1 à C6 sans contradiction avec les documents de conception, AG2, AG3 et le registre maître. Il est **cohérent**, avec pour seules réserves les arbitrages ouverts.

**Statut documentaire :** « **RÉFÉRENCE PROVISOIRE DE CONCEPTION** ». Ce statut a été proposé à l'issue de la consolidation VISUAL-02.1, puis inscrit dans ce document sur instruction du propriétaire (missions VISUAL-05 et VISUAL-06). Il qualifie uniquement ce document comme référence de conception, à titre provisoire.

Ce statut ne vaut ni autorisation d'intégration des données, ni autorisation d'implémentation Power BI, ni approbation d'arbitrage. Il n'emporte aucune validation des choix techniques, des visuels en attente d'arbitrage ou des éléments bloqués (§13, §15). Les arbitrages ouverts et les preuves manquantes (§17) restent à traiter.

## 17. Preuves manquantes
- **C3** reste une dépendance probable : aucun document n'établit explicitement le lien entre la mesure des retours internes et O-08.
- Le contenu de `Coverage_Note` n'est défini dans aucun document.
- Pour le HNRP, aucune date de référence ponctuelle n'est documentée : seule la période « planification 2026 » l'est.
- La première maquette de référence n'a jamais été consultée.
- Les codes couleur officiels de l'IPC, les contrastes WCAG et les licences des photographies restent à vérifier.
