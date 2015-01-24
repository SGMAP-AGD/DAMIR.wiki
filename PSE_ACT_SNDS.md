Cette variable n'est pas simplement une précision de [[PSE_ACT_CAT]] car cette dernière apporte une autre information par exemple dans le cas d'un auxilaire médical salarié d'un médecin.

* Dans l'exemple d'une infirmière salariée d'un médecin: 

    PSE_ACT_SNDS=24 (infirmier) et PSE_ACT_CAT=01 (médecin)
* Dans le cas d'une infirmière à son compte

    PSE_ACT_SNDS=24 (infirmier) et PSE_ACT_CAT=6 (infirmier)


En revanche, elle est précisée par [[PSE_SPE_SNDS]] lorsque l'exécutant appartient à la catégorie des médecins.


| PSE_ACT_SNDS | Libellé Nature d'Activité PS Exécutant |
|----|----|
| 0 | NON RENSEIGNE |
| 19 | CHIRURGIE DENTAIRE |
| 21 | SAGE-FEMME |
| 24 | INFIRMIER |
| 26 | MASSEUR - KINESITHERAPEUTE |
| 27 | PEDICURE-PODOLOGUE |
| 28 | ORTHOPHONISTE |
| 29 | ORTHOPTISTE |
| 30 | LABORATOIRE |
| 50 | PHARMACIE |
| 55 | TRANSPORTEUR |
| 60 | FOURNISSEUR |
| 90 | ETABLISSEMENT DE SANTE |
| 99 | VALEUR INCONNUE |