Le [[fichier N]] a initialement 27 variables. Un certain nombre d'entre elles sont redondantes. En particulier, 10 variables qualitatives sont présentes à la fois avec une modalité codée et avec les libellés associés à ces modalités. 

On peut ou bien conserver les libellés, c'est le choix qui a été fait par [OpenDataSoft](http://public.opendatasoft.com/explore/dataset/depenses-dassurance-maladie-hors-prestations-hospitalieres/?tab=table) ou bien conserver les modalités et associés les libellés par ailleurs, ce choix a été fait [ici](https://github.com/SGMAP-AGD/DAMIR).

Dans le premier cas, la base qui fait au départ 2,51 Go produit un csv qui fait 2,4 Go (à vérifier) dans le second, les fichiers finaux font 800 Mo.

On trouvera un code qui peut générer ces bases [ici](https://github.com/SGMAP-AGD/DAMIR/blob/master/Fichiers_R/nettoyage_fichier_r.py)