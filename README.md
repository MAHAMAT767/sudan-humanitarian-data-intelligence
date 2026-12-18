# Sudan Humanitarian Data Intelligence

Tableau de bord Power BI consacré à la situation humanitaire au Soudan : besoins humanitaires, insécurité alimentaire aiguë et financement humanitaire, à partir de sources publiques diffusées sur HDX (Humanitarian Data Exchange).

> Projet de portfolio en analyse de données. Ce n'est ni un système opérationnel de suivi humanitaire, ni un outil en temps réel : les chiffres sont des instantanés de publications officielles récupérés en décembre 2026, présentés tels que publiés.

---

## Contexte

Le Soudan traverse une crise humanitaire de grande ampleur, aggravée par le conflit armé déclenché en avril 2023. Les organisations humanitaires publient des données de nature différente : besoins estimés (plan de besoins et de réponse humanitaires, HNRP), insécurité alimentaire (analyses IPC), déplacements (OIM/DTM) et financements déclarés (FTS). Ces sources n'ont ni les mêmes définitions, ni les mêmes périmètres, ni les mêmes dates.

## Objectif

Rassembler ces sources dans un modèle de données unique, traçable et documenté, et les présenter sans les combiner abusivement :

- chaque chiffre est affiché tel que publié, avec sa source, sa date et ses limites ;
- aucune estimation, imputation ou addition entre sources de définitions différentes ;
- les écarts entre sources sont montrés, pas corrigés.

## Sources

| Source | Contenu utilisé | Usage dans le tableau de bord | Licence déclarée sur HDX |
|---|---|---|---|
| OCHA — HNRP 2026 et JIAF (`sudan-humanitarian-needs`, `sdn-jiaf-humanitarian-needs-pin-and-severity`) | Personnes dans le besoin (PiN) et cibles par localité, groupe de population et cluster | Pages 1 et 2 | CC BY |
| IPC — groupe de travail technique national (`sudan-acute-food-insecurity-country-data`) | Populations par phase IPC, niveaux national, États et zones, 8 cycles d'analyse | Pages 1 et 3 | CC0 |
| OCHA — FTS (`sdn-requirements-and-funding-data`), instantané du 8 décembre 2026 | Besoins et montants « funding » par plan et par cluster, flux financiers | Page 4 | CC BY-IGO |
| OCHA — COD-AB Soudan (`cod-ab-sdn`, version 01) | Limites administratives : 18 États, 188 localités | Référentiel géographique et carte | CC BY-IGO |
| OIM — DTM (`sudan-displacement-situation-countrywide-idps-iom-dtm`), instantané 11 du 27 octobre 2026 | Personnes déplacées internes et personnes retournées | **Non intégrée** au tableau de bord versionné ni à ce dépôt : les conditions d'utilisation de l'OIM restent à confirmer | CC BY sur HDX ; conditions OIM non vérifiées |

Le détail des fichiers sources (noms, empreintes SHA-256, dates de récupération, adresses de téléchargement) figure dans `04_DOCUMENTATION/RAW_FILES_MANIFEST.csv`.

## Version du dashboard

- Version actuelle : **v1.8.1**.
- Carte géographique : les 18 États du Soudan (`SDN.001` à `SDN.018`) ; Abyei et Hala'ib sont exclus du périmètre cartographique (voir « Carte des 18 États »).
- Avertissements COD-AB intégrés au tableau de bord : légende de la carte (page 2) et bloc « Géographie et carte » (page 5).
- Modèle analytique inchangé par rapport à la v1.8 (tables, relations, mesures DAX et données) ; la v1.8.1 actualise la mention de version affichée dans l'en-tête des pages.
- Le fichier Power BI (`.pbix`) n'est pas publié dans ce dépôt.
- Le dépôt contient la documentation et les références autorisées (notes de conception, rapports de qualité, nomenclatures françaises) ; il ne contient ni les données RAW ni les données DTM.

## Pages du tableau de bord (version 1.8.1)

1. **Vue d'ensemble du Soudan** — indicateurs clés des besoins (HNRP 2026) et de l'insécurité alimentaire (IPC).
2. **Besoins humanitaires** — PiN et populations ciblées par cluster, par groupe de population et par État, avec la carte des 18 États.
3. **Sécurité alimentaire** — populations par phase IPC aux niveaux national, États et zones, par cycle d'analyse et type de validité (situation actuelle ou projection).
4. **Financement humanitaire** — plan FTS 1514 (HNRP 2026) : besoins financiers, montant « funding », ventilation par cluster et écart entre fichiers.
5. **Sources et méthodologie** — provenance des données, méthode, limites et précisions géographiques.

## Carte des 18 États

- Visuel « Carte de formes » (Shape Map) de Power BI, page 2.
- Géométries : fichier TopoJSON dérivé de la couche ADM1 du COD-AB, sans simplification ; les sommets sont ceux de la source, seul leur sens de parcours est inversé pour la compatibilité avec le visuel. Méthode et contrôles : `06_POWER_BI/ASSETS/SDN_ADM1_18_STATES_TOPOJSON_DERIVATION.md`.
- Correspondance par P-code (`SDN.001` à `SDN.018`) ; libellés français validés dans l'info-bulle.
- Indicateur représenté : PiN intersectoriel (HNRP 2026, feuille IC). La carte ne représente pas de données de déplacement.
- Abyei (`XAB`) et Hala'ib (`XHT`) sont exclus du périmètre cartographique ; leur absence ne résout pas leur statut territorial ; aucune géométrie ni valeur humanitaire n'est ajoutée pour ces entités.
- Avertissements COD-AB : les noms et limites n'impliquent aucune reconnaissance par l'ONU ; la frontière Soudan / Soudan du Sud n'est pas déterminée ; le statut d'Abyei n'est pas déterminé. Hala'ib : les arcs ont été ajoutés pour la cartographie et ne constituent pas des limites administratives OCHA.

## Principaux indicateurs (valeurs de référence)

| Indicateur | Valeur | Source et périmètre |
|---|---|---|
| Personnes dans le besoin (PiN), intersectoriel | 33 699 770 | HNRP 2026, feuille IC (inclut les personnes réfugiées) |
| Population ciblée, intersectorielle | 20 419 162,7 | HNRP 2026, feuille IC ; chiffre de planification |
| Population analysée (IPC) | 47 535 794 | IPC, analyse de janvier 2026, situation actuelle |
| Population en phase IPC 3 ou plus | 19 466 533 | Idem |
| Population en phase IPC 5 (Catastrophe/Famine) | 134 808 | Idem |
| Besoins financiers du plan | 2 866 228 593 USD | FTS, plan 1514, fichier besoins/financement |
| Montant « funding » du plan | 1 463 150 610 USD | FTS, plan 1514 ; définition de « funding » à confirmer |
| Total ventilé par cluster | 1 470 465 928 USD | FTS, fichier des clusters pays, plan 1514 |
| Écart entre les deux fichiers FTS | 7 315 318 USD | Provisoire et non réconcilié |

## Limites méthodologiques

- Le PiN mesure un besoin estimé ; la cible est une population planifiée. Aucun de ces chiffres ne correspond à des personnes atteintes.
- Les PiN des clusters ne s'additionnent pas : une personne peut avoir des besoins dans plusieurs secteurs. Seul le PiN intersectoriel est un total.
- Les populations de sources différentes (HNRP, IPC, DTM) ne sont jamais additionnées, soustraites ni comparées en ratio.
- IPC : les niveaux national, États et zones sont des publications distinctes, jamais additionnées entre elles ; les projections ne sont pas présentées comme des observations ; aucun pourcentage n'est calculé. En janvier 2026, quatre États IPC ont des lignes en double : leurs valeurs restent vides.
- Phase IPC 5 : « Catastrophe » s'applique aux ménages et « Famine » aux zones ; une population en phase 5 n'est pas automatiquement en situation de famine.
- FTS : le montant « funding » n'est pas présenté comme un financement reçu ; l'écart entre fichiers n'est ni corrigé ni réparti.
- Le PiN du cluster « Transferts monétaires à usages multiples » n'est pas disponible dans la source : la cellule reste vide, jamais remplacée par zéro.
- Les données sont des instantanés de décembre 2026 ; elles ne sont pas mises à jour automatiquement.

## Précautions d'interprétation

- Le tableau de bord ne mesure ni l'assistance fournie, ni les bénéficiaires atteints, ni l'efficacité de la réponse humanitaire.
- Une valeur vide signifie « non disponible » ; elle n'est jamais assimilée à zéro.
- La carte sert à situer les États ; elle ne prend aucune position sur le statut des territoires.

## Technologies

- Power BI Desktop : modèle en étoile (10 tables, 6 relations, 8 mesures DAX), visuel « Carte de formes », format projet PBIP/TMDL pour les révisions.
- Python 3.10 (pandas, openpyxl) pour la préparation des données ; les scripts ne sont pas publiés dans ce dépôt.
- TopoJSON pour les limites administratives.
- Documentation au format Markdown et CSV.

## Structure du dépôt

```text
.
├── README.md
├── .gitignore
├── 04_DOCUMENTATION/
│   ├── RAW_FILES_MANIFEST.csv              Inventaire des fichiers sources (métadonnées, sans données)
│   ├── DASHBOARD_DESIGN/
│   │   └── VISUAL_02_1_DESIGN_REFERENCE.md Référence de conception visuelle
│   └── MODEL_DESIGN/
│       ├── COD_AB_REQUIRED_FILES.md        Fichiers COD-AB nécessaires
│       ├── DAX_MEASURES_PROPOSAL.md         Propositions de mesures DAX
│       ├── OPEN_QUESTIONS_AND_RISKS.md      Décisions, questions ouvertes et limites
│       └── SOURCE_TO_MODEL_MAPPING.md       Correspondance sources → modèle
├── 05_QUALITY_REPORTS/
│   ├── AUDIT_GLOBAL_MASTER_REGISTER.md     Registre des anomalies
│   └── COD_AB_AUDIT_REPORT.md              Audit du référentiel géographique
├── 06_POWER_BI/
│   └── ASSETS/
│       └── SDN_ADM1_18_STATES_TOPOJSON_DERIVATION.md  Provenance et méthode du TopoJSON
└── 07_REFERENCE_LABELS_FR/                  Nomenclatures françaises validées (7 tables CSV)
```

## Contenu non publié

Ce dépôt ne publie pas une copie complète du projet. Sont volontairement exclus :

- les fichiers sources bruts et les données préparées ;
- toutes les données DTM, y compris agrégées ;
- le fichier Power BI (`.pbix`) et le fichier TopoJSON, qui contiennent ou dérivent de données dont les conditions de redistribution n'ont pas été vérifiées ;
- les scripts de préparation ;
- les documents de conception qui citent des totaux DTM (dictionnaire de données, schéma en étoile, journal de transformation, rapport de contrôle qualité pilote) ;
- les sauvegardes, copies de travail et fichiers temporaires.

## Licences et attribution

- Les licences indiquées dans la section « Sources » sont celles déclarées sur HDX au moment de la récupération. Leur conformité juridique n'a pas été vérifiée, et les conditions d'utilisation propres à l'OIM pour les données DTM ne sont pas confirmées.
- Aucune donnée source n'est redistribuée dans ce dépôt.
- L'affichage systématique de la licence et de l'attribution dans le tableau de bord reste un point ouvert du registre des anomalies (AG2-012b).
- Ce dépôt ne déclare pas de licence de réutilisation pour son propre contenu.
- Attribution des données géographiques : COD-AB Soudan, OCHA (version 01), sous réserve des avertissements rappelés dans la section « Carte des 18 États ».
