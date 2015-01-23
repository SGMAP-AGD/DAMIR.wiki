On accède au serveur par un clé SSH.
Sur windows, putty est ton ami. Sur Linux ou Mac, il suffit d'ouvrir un terminal. 

Sur le serveur on peut utiliser shell postgres en tapant `psql`. 

On peut se connecter au serveur grâce à la commande `psql`. Sur Linux,  : 

    psql -h 192.168.1.200 -d damir -u username -w password

Les commandes utiles sont:
* `\d` : liste des tables
* `\?` : liste des fonction
* `\h ` + nom de la fonction : aide sur la fonction.

On peut voir la liste des tables : 

    \d

On voit par exemple qu'il y a une table qui s'appelle r201001. On peut voir son schéma grâce à la commande `\d` : 

    \d r201001

On peut aussi voir 10 premières lignes de la table `r201001` : 

    SELECT * FROM r201001 LIMIT 10;

On peut exporter une sélection en CSV à l'aide de la commance `\COPY` : 

    \COPY (SELECT * FROM r201001 LIMIT 10) TO /home/damir/test.csv WITH CSV;

