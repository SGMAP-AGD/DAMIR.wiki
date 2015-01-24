
#### Sujets/groupes de travail

Chacun peut ajouter ses propositions de sujets sur le [framapad](https://lite5.framapad.org/p/cj490HuTrn) de l'événement. 

#### Accès aux données

Les données sont stockées sur un serveur dans une base [PostgreSQL](https://fr.wikipedia.org/wiki/PostgreSQL). 

* [Quelques commandes pour se connecter au serveur et effectuer des requêtes](serveur du hackathon)

#### Données supplémentaires

Voici une liste de jeux de données qui peuvent être appariés avec les données du DAMIR: 

* Données démographiques:
   * [Population par an](population par an)
   * [Categories professionelles et situations administratives](structure population)

* [Fichiers de population protégées](population protégée)

* Données sur l’indicateur d’accessibilité potentielle localisée (APL):
   * [Fichier sur DataGouv](https://www.data.gouv.fr/fr/datasets/donnees-sur-lindicateur-daccessibilite-potentielle-localisee-apl/) 
   * [Fichier mis en forme](https://github.com/SGMAP-AGD/DAMIR/tree/master/fichiers_supplementaires/APL)

* Le [Répertoire partagé des Professionnels de Santé](https://github.com/SGMAP-AGD/DAMIR/tree/master/fichiers_supplementaires/rpps) contient les effectifs des médecins par spécialité, région d'inscription et mode d'exercice au 1er janvier 2013 et au 1er janvier 2014

* Les [[données du PMSI]] fournies par l'ATIH.

* Les [limites administratives des départements](https://www.data.gouv.fr/fr/datasets/limites-administratives-francaises-issues-d-openstreetmap/) pour faire de la cartographie.

* [Base des accidents de la route](https://www.data.gouv.fr/fr/datasets/base-de-donnees-accidents-corporels-de-la-circulation-sur-6-annees/)


## Base PostgreSQL

### Se connecter

On peut se connecter au serveur grâce à la commande `psql`. Sur Linux et Mac, il suffit d'ouvrir un terminal. Sur Windows, il faut utiliser [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) : 

    psql -h 192.168.1.200 -d damir -U username

Il faut ensuite rentrer le mot de passe. 

### Faire des requêtes

Les commandes utiles sont:
* `\d` : liste des tables
* `\?` : liste des fonction
* `\h ` + nom de la fonction : aide sur la fonction.

On peut voir la liste des tables : 

    \d

On voit par exemple qu'il y a une table qui s'appelle r201001. On peut voir son schéma grâce à la commande `\d` : 

    \d r201001

On peut aussi ( et c'est conseillé) voir 10 premières lignes de la table `r201001` : 

    SELECT * FROM r201001 LIMIT 10;

On peut exporter une sélection en CSV à l'aide de la commance `\COPY` : 

    \COPY (SELECT * FROM r201001 LIMIT 10) TO /home/damir/test.csv WITH CSV;

On peut faire la somme de la variable montant remboursé (`rem_mon`) : 

    SELECT SUM(rem_mon) FROM r201001;

On peut aussi faire la somme de cette même variable par région : 

    SELECT region, SUM(rem_mon) from r201001 group by region;

On peut faire la même chose et l'exporter en CSV : 

    \COPY (SELECT region, SUM(rem_mon) from r201001 group by region) TO /home/damir/group_by_region.csv CSV;

### Pour aller plus loin

Récupérer la liste des tables qui commencent par n : 

    select table_name from information_schema.tables where table_schema like 'public' and table_name like 'n%' ;

Récupérer la liste des vues:

    select table_name from INFORMATION_SCHEMA.views WHERE table_schema = ANY (current_schemas(false));

Sélectionner 1000 lignes au hasard dans r_201001:

    select * from r_201001 order by random() limit 1000;

Faire une jointure entre un table r et la table cpam:

    SELECT r.* ,c.dpt ,c.region ,c.l_dpt ,c.l_region FROM r_201001 r JOIN cpam c on r.cpam = c.cpam LIMIT 10;

Faire une vue de r_full avec moins de variables et donc un fichier plus léger et facile à manipuler, on peut faire:

    CREATE VIEW r_full_without_top_slm_and_rem_tau AS SELECT SUM(rem_mon) AS rem_mon, SUM(rec_mon) AS rec_mon, SUM(dep_mon) AS dep_mon, SUM(act_dnb) AS act_dnb, SUM(act_coe) AS act_coe, asu_nat, ben_qlt, cpam, cpl_cod, exe_spe, exe_spe1, exe_stj1, pre_spe, pre_spe1, pre_stj1, prs_nat, serie FROM r_full GROUP BY asu_nat, ben_qlt, cpam, cpl_cod, exe_spe, exe_spe1, exe_stj1, pre_spe, pre_spe1, pre_stj1, prs_nat, serie, sns_date;
