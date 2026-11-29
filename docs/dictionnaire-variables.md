# Dictionnaire des variables

Table maître `finances_ue_master_clean.csv` : 540 lignes (27 États membres × 20 années, 2005-2024) et 50 colonnes. La table `finances_ue27_clean.csv` reprend les mêmes variables pour l'agrégat UE-27 (colonne `zone` à la place de `cle`, `geo`, `pays`).

Les codes entre parenthèses sont les postes des comptes nationaux Eurostat (`na_item`) dont proviennent les colonnes. Conventions : les colonnes `*_pib` sont en pourcentage du PIB, les colonnes `*_meur` en millions d'euros courants. Un solde négatif est un déficit.

## Identification

| Colonne | Description |
|---|---|
| `cle` | clé unique pays + année, par exemple `AT_2005` |
| `geo` | code pays Eurostat (`EL` pour la Grèce) |
| `pays` | nom du pays |
| `annee` | année, 2005 à 2024 |

## Dette, solde et PIB

| Colonne | Description |
|---|---|
| `dette_pib`, `dette_meur` | dette brute des administrations publiques (`GD`) |
| `solde_pib`, `solde_meur` | capacité (+) ou besoin (−) de financement, c'est-à-dire le solde budgétaire (`B9`) |
| `interets_pib`, `interets_meur` | intérêts à payer (`D41PAY`) |
| `pib_meur` | produit intérieur brut (`B1GQ`) |

## Recettes et dépenses

| Colonne | Description |
|---|---|
| `recettes_pib`, `recettes_meur` | recettes totales (`TR`) |
| `depenses_pib`, `depenses_meur` | dépenses totales (`TE`) |
| `impots_production_pib` | impôts sur la production et les importations (`D2REC`) |
| `impots_revenu_pib` | impôts courants sur le revenu et le patrimoine (`D5REC`) |
| `cotisations_sociales_pib` | cotisations sociales (`D61REC`) |
| `salaires_publics_pib` | rémunération des salariés des administrations publiques (`D1PAY`) |
| `prestations_sociales_pib` | prestations sociales autres que transferts sociaux en nature (`D62PAY`) |

## Dépenses par fonction (COFOG)

Dix colonnes en `_meur` et dix en `_pib`, une par division : `services_generaux` (dont la charge de la dette), `defense`, `ordre_securite`, `affaires_economiques`, `environnement`, `logement`, `sante`, `culture_loisirs`, `enseignement`, `protection_sociale`. Elles sont vides pour la Slovaquie de 2005 à 2009. Cette ventilation ne figure pas dans les deux exports bruts du projet, elle vient de la table `depenses_fonction_plt`.

## Indicateurs calculés dans le notebook

| Colonne | Calcul |
|---|---|
| `solde_primaire_pib`, `solde_primaire_meur` | solde + intérêts : solde hors charge de la dette |
| `part_interets_recettes` | intérêts / recettes × 100, arrondi à deux décimales |
| `var_dette_pib` | variation annuelle du ratio dette / PIB, en points de PIB (vide la première année) |
| `var_pib_pct` | croissance annuelle du PIB nominal, en % (vide la première année) |
| `zone_euro` | `Zone Euro` si le pays en fait partie en 2024 (20 pays), sinon `Hors Zone Euro` ; appliqué à toutes les années |
| `periode` | 2005-2007 (Pré-crise), 2008-2013 (Crises), 2014-2019 (Consolidation), 2020-2024 (COVID & Post-COVID) |
| `respect_dette_60` | `dette_pib` ≤ 60 |
| `respect_deficit_3` | `solde_pib` ≥ −3 |
| `respect_maastricht` | les deux critères respectés la même année |
