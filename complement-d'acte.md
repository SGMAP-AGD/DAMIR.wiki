Cette variable permet de toper les suppléments tarifés, ajouté au montant de l’acte lorsqu'il est réalisé dans un contexte spécifique ( majoration de nuit, de dimanche ou jour férié, urgence) 

Par exemple, une consultation C exécutée de nuit donne lieu à 2 lignes PRS_NAT=1111 et CPL_COD=0 (SANS MAJORATION) 23 euros PRS_NAT=1111 et CPL_COD=1 (MAJORATION DE NUIT) 19.06 euros (si de 20h à 0h ou de 6h à 8h)

| cpl_cod | l_cpl_cod |
|----|----|
| 0 | Sans majoration |
| 1 | Majoration de nuit |
| 2 | Majoration de dimance et jour férié |
| 3 | Majoration d urgence |