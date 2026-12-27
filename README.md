# Sudan Humanitarian Data Intelligence

**Documentation publique — mise à jour du 27 décembre 2026**

Sudan Humanitarian Data Intelligence est un projet indépendant de portfolio consacré à l'analyse et à la visualisation de l'information humanitaire relative au Soudan. Il présente une démarche de travail fondée sur la traçabilité des sources, la transparence méthodologique et la prudence dans la réutilisation des données.

## Démonstration vidéo

Une présentation vidéo du tableau de bord Power BI est disponible sur LinkedIn : https://lnkd.in/p/duS5nS57

## Aperçu du tableau de bord

Captures du rapport Power BI v1.8.1 (décembre 2026). Les chiffres sont des instantanés de publications officielles, présentés tels que publiés.

**Besoins humanitaires** : personnes dans le besoin et populations ciblées, par cluster et par État.

![Page Besoins humanitaires](docs/images/01_besoins_humanitaires.png)

*Données : HNRP 2026 / JIAF, OCHA et partenaires humanitaires, via HDX (licence indiquée sur HDX : CC BY). Carte adaptée des limites administratives COD-AB (OCHA, CC BY-IGO) : les limites et noms des États n'impliquent aucune approbation officielle des Nations Unies.*

**Filtre État : Khartoum** : la page se met à jour pour l'État sélectionné.

![Page Besoins humanitaires filtrée sur Khartoum](docs/images/02_filtre_etat_khartoum.png)

*Mêmes sources que ci-dessus.*

**Financement humanitaire** : besoins du plan et montants « funding » déclarés.

![Page Financement humanitaire](docs/images/03_financement_humanitaire.png)

*Données : based on Financial Tracking Service (FTS), 08/12/2026, https://fts.unocha.org/ (licence indiquée sur HDX : CC BY-IGO). Les montants déclarés ne correspondent pas nécessairement aux sommes reçues ou dépensées.*

## Périmètre de cette documentation

Cette version est volontairement limitée à la documentation descriptive et méthodologique.

Elle ne contient :
- aucun fichier de données source ou transformées ;
- aucun tableau de bord Power BI (`.pbix` ou `.pbip`) ;
- aucun contenu IPC ou DTM ;
- aucun fichier de géométrie ou de carte dérivée.

Trois captures d'écran du rapport Power BI v1.8.1 sont incluses dans `docs/images` (voir « Aperçu du tableau de bord »). Elles montrent des visualisations dérivées de données publiques ; les sources sont indiquées sous chaque image.

Les informations IPC sont exclues de cette version en attendant une clarification écrite sur le conflit entre la licence affichée sur HDX et les conditions IPC consultées. Les informations DTM sont exclues du périmètre public.

## Axes du projet

Le projet complet étudie plusieurs dimensions de la situation humanitaire : besoins, sécurité alimentaire, financement et déplacements. Cette documentation publique ne décrit que les éléments pour lesquels une publication documentaire prudente est possible à ce stade.

## Principes méthodologiques

- Distinguer les besoins, les cibles et les financements.
- Ne pas additionner des populations ou indicateurs dont les définitions et périmètres diffèrent.
- Conserver la date de référence et la source de chaque indicateur.
- Distinguer les données sources, les transformations et les résultats calculés.
- Signaler les limites géographiques et méthodologiques.
- Ne pas présenter le projet comme un produit officiel d'une organisation humanitaire.

## Documents

- [Sources et conditions de réutilisation](docs/SOURCES.md)
- [Présentation du modèle analytique](docs/DATA_MODEL.md)
- [Mentions et attributions](NOTICE.md)
- [Contrôle de publication](PUBLICATION_CHECKLIST.md)

## Statut

**Documentation publique du projet, mise à jour le 27/12/2026.** La publication de ce dépôt a été décidée par l'auteur le 27/12/2026. Elle n'a pas fait l'objet d'une validation juridique ; les points encore ouverts sont listés dans [PUBLICATION_CHECKLIST.md](PUBLICATION_CHECKLIST.md).

La présence d'une source dans la documentation ne signifie pas que ses données, extractions, cartes, indicateurs ou visualisations peuvent être redistribués. Toute publication de contenu dérivé doit respecter la licence et les conditions applicables à la ressource exacte utilisée.

Les contenus originaux de cette documentation sont protégés : **tous droits réservés — All rights reserved.** Voir [NOTICE.md](NOTICE.md).

## Avertissement

Projet indépendant à vocation académique et de portfolio. Il ne constitue pas une évaluation humanitaire officielle, un produit opérationnel, ni une position d'une organisation des Nations Unies ou d'un partenaire humanitaire.
