

> On a bien PRS_PAI_MNT = PRS_RMB_BASE + PRS_DEP_MNT ?

La variable PRS_DEP_MNT correspond aux dépassements d'HONORAIRES.
Donc PRS_PAI_MNT=PRS_RMB_BASE + PRS_DEP_MNT  n'est valable que sur ce champs.

Par exemple, pour l'optique, PRS_DEP_MNT=0
Par contre, PRS_PAI_MNT comprend bien les dépassements.
Il est possible de calculer ce dépassement par PRS_PAI_MNT-PRS_RMB_BASE