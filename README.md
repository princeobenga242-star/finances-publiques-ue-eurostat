# Finances publiques de l'Union européenne, 2005-2024

Analyse en Python (pandas) des finances publiques des 27 États membres de l'UE à partir des statistiques Eurostat : dette, déficit, charge d'intérêts, recettes, dépenses et structure des dépenses par fonction. Le travail va de l'import des exports bruts à l'analyse exploratoire, en passant par l'audit de qualité, le nettoyage et la construction d'une table de référence de 540 observations (27 pays × 20 ans).

Le dépôt contient le notebook, les six figures qu'il produit et la documentation des données et des variables.

## Questions posées

- Où en sont les 27 pays face aux seuils de Maastricht (dette ≤ 60 % du PIB, déficit ≤ 3 % du PIB) ?
- Comment la dette et le solde de l'UE ont-ils évolué entre la période d'avant-crise et 2024 ?
- Quels pays portent la charge d'intérêts la plus lourde, rapportée au PIB et aux recettes ?
- Comment se répartissent les dépenses publiques entre fonctions (protection sociale, santé, enseignement, etc.) ?

## Données

| | |
|---|---|
| Source | Eurostat, comptes des administrations publiques (`gov_10a_main`, `gov_10dd_edpt1`) |
| Périmètre | 27 États membres et agrégat UE-27 |
| Période | 2005-2024 |
| Unités | millions d'euros courants et % du PIB |
| Volume | table maître de 540 lignes et 50 colonnes ; exports bruts de 14 008 et 248 lignes |

Les données ne sont pas versionnées : [`data/README.md`](data/README.md) décrit chaque fichier, l'organisation attendue et les particularités des exports (clé composite, valeurs manquantes codées, drapeaux Eurostat accolés aux nombres). Les variables sont détaillées dans le [dictionnaire](docs/dictionnaire-variables.md).

## Méthode

1. **Import** de sept fichiers : deux exports Eurostat bruts, quatre tables analytiques par pays et par année, un référentiel de codes géographiques.
2. **Audit** : types, doublons, valeurs manquantes, couverture des tables entre elles. Il révèle cinq observations absentes de la ventilation par fonction (Slovaquie, 2005-2009), qui entraînent cinq années vides pour l'agrégat UE-27.
3. **Nettoyage** : séparation de la clé composite, passage en format long, extraction des drapeaux Eurostat, conversion des valeurs en nombres.
4. **Consolidation** : jointure des tables sur la clé pays-année sans perte de lignes, puis calcul du solde primaire, de la part des intérêts dans les recettes, des variations annuelles, de l'appartenance à la zone euro, de quatre sous-périodes et des indicateurs de respect des critères de Maastricht.
5. **Analyse exploratoire** : six figures et une synthèse.

Les tables analytiques de dette, de solde, de recettes et de dépenses ont été recoupées avec les exports bruts : les 540 observations concordent exactement.

## Principaux résultats

### UE-27 en 2024

| Indicateur | Valeur |
|---|---|
| PIB | 18,04 billions d'euros |
| Dette publique | 80,7 % du PIB (14,55 billions d'euros) |
| Solde budgétaire | −3,1 % du PIB |
| Solde primaire (hors intérêts) | −1,2 % du PIB |
| Recettes / dépenses | 46,0 % / 49,1 % du PIB |

### Trajectoire 2005-2024

La dette de l'UE-27 passe de 62,4 % du PIB en 2007 à 89,5 % en 2020, puis redescend à 80,7 % en 2024. Le déficit atteint 6,1 % du PIB en 2009 et 6,7 % en 2020, les deux années de choc.

![Trajectoire de la dette et du solde](figures/01_trajectoire_dette_solde.png)

### Critères de Maastricht en 2024

11 pays sur 27 respectent les deux critères : Bulgarie, Tchéquie, Danemark, Estonie, Croatie, Irlande, Lituanie, Luxembourg, Lettonie, Pays-Bas et Suède. 12 pays dépassent 60 % de dette, 11 ont un déficit supérieur à 3 % du PIB, 7 cumulent les deux. 20 pays sont dans la zone euro, 7 en dehors.

Les écarts de dette sont très larges : de 154,2 % pour la Grèce à 23,5 % pour l'Estonie.

| Dettes les plus élevées (% du PIB) | | Dettes les plus faibles (% du PIB) | |
|---|---|---|---|
| Grèce | 154,2 | Estonie | 23,5 |
| Italie | 134,7 | Bulgarie | 23,8 |
| France | 112,6 | Luxembourg | 26,3 |
| Belgique | 103,9 | Danemark | 30,5 |
| Espagne | 101,6 | Suède | 34,2 |

Les soldes les plus dégradés sont ceux de la Roumanie (−9,3 % du PIB), de la Pologne (−6,4 %), de la France (−5,8 %), de la Slovaquie (−5,3 %) et de la Hongrie (−5,1 %).

![Positionnement des 27 pays face aux critères de Maastricht](figures/02_maastricht_2024.png)

### Charge d'intérêts

Rapportée au PIB, la charge d'intérêts est la plus lourde en Hongrie (4,9 %), en Italie (3,9 %), en Grèce (3,5 %), puis en Espagne et en Roumanie (2,4 % chacune). Rapportée aux recettes publiques, elle absorbe 11,55 % des recettes en Hongrie, 8,25 % en Italie et 7,14 % en Roumanie.

![Recettes, dépenses et charge d'intérêts en 2024](figures/03_recettes_depenses_interets_2024.png)

### Structure des dépenses

La protection sociale est le premier poste de dépenses dans les 27 pays en 2024. Pour l'UE-27, elle représente 19,6 % du PIB, devant la santé (7,3 %), les services généraux, charge de la dette comprise (6,1 %), les affaires économiques (5,3 %) et l'enseignement (4,7 %).

![Dépenses publiques par fonction en 2024](figures/04_depenses_fonctions_cofog_2024.png)

### Évolution du solde par pays

![Solde budgétaire par pays et par année](figures/05_heatmap_solde_2005_2024.png)

### Corrélations entre agrégats (2024)

![Corrélations entre indicateurs budgétaires](figures/06_correlations_2024.png)

La matrice porte sur 27 observations pour une seule année : elle décrit des associations entre indicateurs, elle ne permet pas de conclure à des relations de cause à effet.

## Structure du dépôt

```
.
├── notebooks/
│   └── Analyse_Finances_Publiques_UE.ipynb   import, audit, nettoyage, consolidation, analyse
├── figures/                                  six graphiques produits par le notebook
├── data/
│   └── README.md                             description des fichiers (données non versionnées)
├── docs/
│   └── dictionnaire-variables.md             variables de la table maître
├── requirements.txt
├── LICENSE
└── README.md
```

## Exécuter le notebook

1. Installer les dépendances : `pip install -r requirements.txt`.
2. Télécharger les exports Eurostat et réunir les sept fichiers sources dans `data/raw/` (liste dans [`data/README.md`](data/README.md)).
3. Ouvrir `notebooks/Analyse_Finances_Publiques_UE.ipynb` dans Jupyter et exécuter toutes les cellules. Le notebook crée `data/clean/` pour les fichiers nettoyés et réécrit les figures dans `figures/`.

Le notebook a été exécuté avec Python 3.14, pandas 3.1 et NumPy 2.5.

## Limites

- **Tables analytiques reprises telles quelles.** Les quatre tables `*_plt` sont auditées mais pas reconstruites depuis les exports bruts. Les recoupements faits confirment la dette, le solde, les intérêts, le PIB, les recettes, les dépenses et leurs composantes. La ventilation par fonction n'a pas de source brute dans le projet et n'a donc pas pu être vérifiée.
- **Ventilation par fonction incomplète.** Elle manque pour la Slovaquie de 2005 à 2009, donc aussi pour l'agrégat UE-27 sur ces cinq années. Les analyses par fonction portent sur 2024, année complète.
- **Écarts comptables résiduels.** L'écart maximal entre « recettes − dépenses » et le solde publié est de 937,9 M€ (Danemark, 2024), soit 0,24 % du PIB. La somme des dix fonctions diffère des dépenses totales de 26,5 M€ en moyenne et de 1 090 M€ au plus (0,8 % des dépenses). Ces écarts sont faibles, mais ils n'ont pas été expliqués.
- **Zone euro figée en 2024.** La variable `zone_euro` applique la composition de 2024 (20 pays) à toutes les années : elle ne reflète pas les adhésions successives.
- **Période.** Les exports bruts contiennent aussi 2025 ; l'analyse s'arrête à 2024.
- **Analyse descriptive.** Les figures décrivent des niveaux et des évolutions ; elles n'établissent pas de lien de causalité.
- **Immigration et économie française.** La section 8 du notebook vérifie si ces données permettent de mesurer l'apport de l'immigration à l'économie française. Ce n'est pas le cas : les fichiers ne contiennent que des agrégats macro-budgétaires, sans donnée démographique, migratoire ni sur le marché du travail. La section liste les données complémentaires nécessaires.

## Licence

Code et documentation sous licence MIT (voir [`LICENSE`](LICENSE)). Les données sont produites par Eurostat : toute réutilisation doit mentionner la source.
