Cette variable est utile si l'on souhaite travailler sur la CMU_C ou les compléments (Alsace Moselle, Prévention).

Dans ce cas, utiliser les indicateurs non préfiltrés (PRS_) en croisant avec le type de remboursement adapté (CMU_C:5,6).

Pour extraire les montants relevant du Régime Obligatoire et afin d'éviter les doubles comptes, il est nécessaire d'utiliser les indicateurs préfiltrés.([voir cette page](Préfiltré)).

| PRS_REM_TYP | Libellé Type de Remboursement |
|----|----|
| 0 | PRESTATION DE REFERENCE |
| 1 | COMPLEMENT D ACTE |
| 2 | TICKET MODERATEUR HORS CMU |
| 3 | SUPPLEMENT HORS ALSACE MOSELLE |
| 4 | SUPPLEMENT ALSACE MOSELLE |
| 5 | TICKET MODERATEUR  CMU |
| 6 | FORFAIT CMU |
| 99 | VALEUR INCONNUE |