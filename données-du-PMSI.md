L’ATIH met à disposition un fichier par année contenant :
* FINESS : identifiant de l’établissement finess
* Année an
* Code géographique PMSI de résidence du patient codegeo
* Racine du Groupe Homogène de Malades (GHM) : 5 premiers caractères du GHM racine
* Nombre de séjours effectif

En cas de nombre de séjours insuffisant (<5), les résultats ont été sommés sous un code géographique XXXXX par FINESS et par racine.

Les GHM de séances, hors préparation, ne sont pas inclus.

En complément, sont fournies les tables suivantes :
* libelle_finess.csv: Raison sociale du FINESS avec la catégorie, le secteur, le code région et son libellé et le code commune
* libelle_racine_v11e.csv: Libellé des racines de GHM version 11e
* regroupement_racine_v11e.csv: Regroupement des racines de GHM version 11e
* corresp_codegeo_codecom_pop.csv: Correspondances entre le code géographique, la code commune, la population avec le code département et région ainsi que le libellé de la commune pour les données 2013.

A noter que pour le hackathon, les données précédemment décrites et fournies par l'ATIH ont été agrégées au niveau département.

* mco_finess_racine_dep_2011.csv
* mco_finess_racine_dep_2012.csv
* mco_finess_racine_dep_2013.csv