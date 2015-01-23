On accède au serveur par un clé SSH.
Sur windows, putty est ton ami.

Sur le serveur on peut utiliser shell postgres en tapant psql. 

Les commandes utiles sont:
* `\d` : liste des tables
* `\?` : liste des fonction
* `\h ` + nom de la fonction : aide sur la fonction.

pour lire une table (le début), on peut faire : 
`select * from n2009 limit 10;`

pour copier en csv, il faut utiliser la commande `COPY`
