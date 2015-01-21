Le fichier N est un fichier issu du DAMIR, il se situe à un niveau agrégé national.
Le fichier N a été présenté pour la première fois lors d'un hackathon le 26 janvier 2015. 

***
## Origine et Filiation 
Ce dataset vient d'un exploitation du [[DAMIR]]. 
C'est une version enrichie du [[fichier N]]. Il contient en plus la qualité du bénéficiaire, la CPAM du bénéficiaire (un peu plus précis que le département), une information sur la caisse (SLM ou non) et ne contient en revanche pas d'information sur la date de remboursement.
Comme pour le fichier N, on peut construire un [[fichier R simplifié]]

*** 
## Caractéristiques du dataset
### Taille
69,1 Go 

### Format
Un fichier csv par mois sur la période courant de janvier 2010 à novembre 2014.
 
### Variables
Un fichier existe avec la liste et les modalités des variables. On peut le trouver [ici](https://github.com/SGMAP-AGD/DAMIR/blob/master/Fichiers_R/documentation/descriptif_table_R.xls) (cliquer sur raw pour le télécharger)

Il contient les variables suivantes: 

| variable | [[libellé]] |
|----|----|
| act_coe | [[coefficient global]] |
| act_dnb | [[dénombrement]] |
| asu_nat | [[nature d'assurance]] |
| ben_qlt | [[qualité du bénéficiaire]] |
| cpam | [[cpam d'affiliation du bénéficiaire]] |
| cpl_cod | [[complement d'acte]] |
| dep_mon | [[dépassement d'honoraires]] |
| dpt | [[département d'affiliation du bénéficiaire]] |
| exe_spe | [[spécialité exécutant]] |
| exe_spe1 | [[regroupement spécialité exécutant]] |
| exe_stj1 | [[mode d'exercice exécutant]] |
| l_asu_nat | [[libellé assurance]] |
| l_ben_qlt | [[libellé qualité du bénéficiaire]] |
| l_cpam | [[libellé cpam d'affiliation du bénéficiaire]] |
| l_cpl_cod | [[libellé du complément d'acte]] |
| l_dpt | [[libellé du département d'affiliation du bénéficiaire]] |
| l_exe_spe | [[libellé spécialité exécutant]] |
| l_exe_spe1  | [[libellé regroupement spécialité exécutant]] |
| l_exe_stj1 | [[libellé mode d'exercice exécutant]] |
| l_pre_spe | [[libellé spécialité prescripteur]] |
| l_pre_spe1 | [[libelle regroupement spécialité prescripteur]] |
| l_pre_stj1 | [[libellé mode d'exercice prescripteur]] |
| l_prs_nat | [[libellé prestation]] |
| l_region | [[libellé région d'affiliation du bénéficiaire]] |
| l_serie | [[libellé de la série Statistique Mensuelle]] |
| l_top_slm | [[libellé Top Sections Locales Mutualistes]] |
| pre_spe | [[spécialité prescripteur]] |
| pre_spe1 | [[regroupement spécialité prescripteur]] |
| pre_stj1 | [[mode d'exercice prescripteur]] |
| prs_nat | [[prestation]] |
| rec_mon | [[base de remboursement]] |
| region | [[région d'affiliation du bénéficiaire]] |
| rem_mon  | [[montant remboursé]] |
| rem_tau | [[taux de remboursement]] |
| serie | [[série de la Statistique Mensuelle]] |
| sns_date | [[mois et année des soins]] |
| top_slm | [[Top Sections Locales Mutualistes]] |