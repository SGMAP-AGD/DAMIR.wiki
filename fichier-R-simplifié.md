Le [[fichier R]] a initialement 37 variables. Un certain nombre d'entre elles sont redondantes. En particulier, 15 variables qualitatives sont présentes à la fois avec une modalité codée et avec les libellés associés à ces modalités. 

On peut ou bien conserver les libellés ou bien conserver les modalités et associés les libellés par ailleurs, ce choix a été fait [ici](https://github.com/SGMAP-AGD/DAMIR).
Dans le second cas, la base qui fait au départ 69,1 Go produit un csv qui fait 16,1 Go.
On trouvera un code qui peut générer ces bases [ici](https://github.com/SGMAP-AGD/DAMIR/blob/master/Fichiers_R/nettoyage_fichier_r.py)

On peut aussi simplifier le fichier en gardant uniquement les information les plus primaires possibles en supprimant le département et la région que l'on peut retrouver facilement à partir du code de la CPAM. Une autre simplification pourrait venir des variables "regroupement de spécialité de professionels de santé".
