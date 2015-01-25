Les prestations sont mises à disposition préfiltrées au sens du DAMIR pour étudier le Régime Obligatoire.
Cela correspond à la prestation lorsqu'il s'agit d'un remboursement de type "prestation de référence" ou bien "complément d'acte", ou bien "valeur inconnue" ([[PRS_REM_TYP]] vaut alors respectivement 0, 1 et 99).
 

Les indicateurs non préfiltrés sont par-contre utiles pour étudier le champs ne relevant pas du Régime Obligatoire (CMU_C, Compléments Alsace-Moselle et Prévention)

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