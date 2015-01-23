On accède au serveur par un clé SSH.
Sur windows, putty est ton ami.

Sur le serveur on peut utiliser shell postgres en tapant psql. 

Les commandes utiles sont:
* `\d` : liste des tables
* `\?` : liste des fonction
* `\h ` + nom de la fonction : aide sur la fonction.

Voir la liste des tables : 

    \d

Pour voir le schéma d'une table, on peut taper `d nom_de_la_table` : 

    \d r201001

Voir les 10 premières lignes : 

    select * from r201001 limit 10;

pour copier en csv, il faut utiliser la commande `COPY`