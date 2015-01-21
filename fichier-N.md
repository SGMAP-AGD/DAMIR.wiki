Le fichier N est un fichier issu du DAMIR et donc de la base [[SNIIRAM]], il se situe à un niveau agrégé national.
Le fichier N a été mis en ligne sur [data.gouv.fr](https://www.data.gouv.fr/fr/datasets/depenses-d-assurance-maladie-hors-prestations-hospitalieres/) le 16 décembre 2014. 

***
## Origine et Filiation 
Ce dataset vient d'un exploitation du [[DAMIR]]. 
On peut trouver une [[version simplifiée du fichier N]] sur [OpenDataSoft](http://public.opendatasoft.com/explore/dataset/depenses-dassurance-maladie-hors-prestations-hospitalieres/?tab=table).
Un fichier différent mais un peu plus complet est le [[fichier R]]

*** 
## Caractéristiques du dataset

*** Périmètre des données
Régime Général : 85% des dépenses prises en charge par l'ensemble des régimes d'assurance maladie	
France métropolitaine+DOM
	
Champ des prestations prises en charge par l'assurance maladie concernées par ce jeux de données:	
* Soins de ville	
* Prestations en espèce Maternité	
* Incapacité permanente AT, charge d'expertise, préjudice amiante	
* Assurance Invalidité	
* Assurance Décès	


### Taille
Un fichier d'environ 45 Mo par mois, soit pour la période allant de janvier 2010 à octobre 2014 environ 2,6 Go. Pour un mois donné, on a de l'ordre de 180 000 lignes.

### Format
csv
 
### Variables
Des informations peuvent être trouvées sur ce [lien](https://www.data.gouv.fr/s/resources/depenses-d-assurance-maladie-hors-prestations-hospitalieres/community/20141217-155615/descriptif_table_N.xls)

Il contient les variables suivantes: 

| variable | [[libellé]] |
|----|----|
| act_coe | [[coefficient global]] |
| act_dnb | [[dénombrement]] |
| asu_nat | [[nature d'assurance]] |
| cpl_cod | [[complement d'acte]] |
| dep_mon | [[dépassement d'honoraires]] |
| exe_spe | [[spécialité exécutant]] |
| exe_spe1 | [[regroupement spécialité exécutant]] |
| exe_stj1 | [[mode d'exercice exécutant]] |
| l_asu_nat | libellé assurance |
| l_cpl_cod | libellé du complément d'acte |
| l_exe_spe | libellé spécialité exécutant |
| l_exe_spe1  | libellé regroupement spécialité exécutant |
| l_exe_stj1 | libellé mode d'exercice exécutant |
| l_pre_spe | libellé spécialité prescripteur |
| l_pre_spe1 | libelle regroupement spécialité prescripteur |
| l_pre_stj1 | libellé mode d'exercice prescripteur |
| l_prs_nat | libellé prestation |
| l_serie | libellé de la série Statistique Mensuelle |
| pre_spe | [[spécialité prescripteur]] |
| pre_spe1 | [[regroupement spécialité prescripteur]] |
| pre_stj1 | [[mode d'exercice prescripteur]] |
| prs_nat | [[prestation]] |
| rec_mon | [[base de remboursement]] |
| rem_date | [[mois et année de remboursement]] |
| rem_mon  | [[montant remboursé]] |
| rem_tau | [[taux de remboursement]] |
| serie | [[série de la Statistique Mensuelle]] |
| sns_date | [[mois et année des soins]] |
