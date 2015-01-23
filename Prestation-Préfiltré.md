Une préstation préfiltrée au sens du DAMIR correspond à la prestation lorsqu'il s'agit d'un remboursement de type "préstation de référence" ou bien "complément d'acte", ou bien "valeur inconnue" ([[PRS_REM_TYP]] vaut alors respectivement 0, 1 et 99). 

Avec cette variable, on évite les doubles-comptes que l'on a inévitablement lorsque l'on utilise les éléments non filtrés sans croiser avec le type de remboursement PRS_REM_TYP.

Exemple : somme filtrée et non filtrée.

| PRS_REM_TYP | PRS_REM_MNT | FLT_REM_MNT | 
| ---- | ---- | ----|
| 0            | 1.958992e+08 |  1.958992e+08 |  
| 1            | 2.015297e+06 |  2.015297e+06 |
| 2            | 1.061744e+06 |  0.000000e+00 |
| 3            | 6.023020e+03 |  0.000000e+00 |
| 4            | 7.144582e+05 |  0.000000e+00 |
| 5            | 2.997260e+06 |  0.000000e+00 |
| 6            | 7.244788e+05 |  0.000000e+00 |
| 99           | 1.265923e+07 |  1.220281e+07 |