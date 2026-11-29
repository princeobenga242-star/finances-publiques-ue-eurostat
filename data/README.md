# Données

Aucun fichier de données n'est versionné dans ce dépôt (voir `.gitignore`). Les sources sont des exports Eurostat que l'on retélécharge ; les fichiers nettoyés sont régénérés par le notebook.

## Source

Eurostat, statistiques sur les finances publiques des administrations publiques (comptes nationaux, secteur S13) :

| Jeu de données | Contenu |
|---|---|
| `gov_10a_main` | recettes, dépenses et principaux agrégats des administrations publiques |
| `gov_10dd_edpt1` | déficit ou excédent, dette brute et données associées (procédure de déficit excessif) |

Les montants sont en millions d'euros courants (unité `MIO_EUR`) ; les ratios sont en pourcentage du PIB. La réutilisation des données Eurostat suppose de citer la source.

## Organisation attendue

```
data/
├── raw/      fichiers sources (7 fichiers, ci-dessous)
└── clean/    fichiers produits par le notebook
```

Placer les sept fichiers sources dans `data/raw/`, puis exécuter le notebook : il crée `data/clean/` et y écrit les quatre fichiers nettoyés.

## Fichiers sources (`data/raw/`)

| Fichier | Dimensions | Contenu |
|---|---|---|
| `gov_10a_main.csv` | 14 008 lignes × 22 colonnes | export Eurostat brut, format large : une ligne par série, une colonne par année (2005-2024) |
| `gov_10dd_edpt1.csv` | 248 lignes × 22 colonnes | export Eurostat brut, même format |
| `dette_deficit_plt.csv` | 540 lignes × 11 colonnes | par pays et par année : dette, solde, intérêts, PIB (% du PIB et M€) |
| `recettes_depenses_plt.csv` | 540 lignes × 13 colonnes | par pays et par année : recettes, dépenses et principales composantes (% du PIB) |
| `depenses_fonction_plt.csv` | 535 lignes × 24 colonnes | par pays et par année : dépenses par fonction (COFOG, 10 divisions), en M€ et en % du PIB |
| `ue_plt.csv` | 20 lignes × 38 colonnes | agrégat UE-27 par année : mêmes variables que les trois tables précédentes réunies |
| `lib_geo.csv` | 4 292 lignes × 2 colonnes | codes géographiques et libellés, sans ligne d'en-tête |

Les quatre tables `*_plt` sont déjà agrégées par pays et par année (clé `cle` = code pays + année, par exemple `AT_2005`). Le notebook les audite et les consolide, mais ne les reconstruit pas à partir des exports bruts.

Un recoupement fait en dehors du notebook montre que `dette_deficit_plt` et `recettes_depenses_plt` reprennent exactement les exports bruts : sur les 540 observations, aucune différence pour la dette (`GD`), le solde (`B9`), les intérêts (`D41PAY`), le PIB (`B1GQ`), les recettes (`TR`), les dépenses (`TE`) et les cinq composantes de recettes et de dépenses en % du PIB (voir le [dictionnaire](../docs/dictionnaire-variables.md)). La ventilation par fonction de `depenses_fonction_plt` ne peut pas être recoupée : aucun des deux exports bruts ne la contient.

Particularités des exports bruts :

- la première colonne est une clé composite `freq,unit,sector,na_item,geo\TIME_PERIOD` à séparer en cinq dimensions ;
- les en-têtes d'années portent un espace final (`'2005 '`) ;
- les exports vont jusqu'à 2025, alors que les tables analytiques et l'analyse s'arrêtent à 2024 (les fichiers longs nettoyés conservent 2025) ;
- les valeurs manquantes sont codées `:` ou portent le drapeau `m` ;
- les drapeaux Eurostat (`b`, `p`, `e`, `d`) sont accolés aux nombres et doivent être extraits.

## Fichiers produits (`data/clean/`)

| Fichier | Dimensions | Contenu |
|---|---|---|
| `finances_ue_master_clean.csv` | 540 lignes × 50 colonnes | table maître : 27 pays × 20 ans, indicateurs dérivés inclus ([dictionnaire](../docs/dictionnaire-variables.md)) |
| `finances_ue27_clean.csv` | 20 lignes × 40 colonnes | agrégat UE-27 par année, avec solde primaire et part des intérêts dans les recettes |
| `gov_10a_main_long_clean.csv` | 294 168 lignes × 9 colonnes | export `gov_10a_main` en format long : `freq`, `unit`, `sector`, `na_item`, `geo`, `annee`, `valeur_brute`, `flag`, `valeur` |
| `gov_10dd_edpt1_long_clean.csv` | 5 208 lignes × 9 colonnes | export `gov_10dd_edpt1` en format long, mêmes colonnes |

Les fichiers sont écrits en UTF-8 avec BOM (`utf-8-sig`) pour une ouverture directe dans Excel.
