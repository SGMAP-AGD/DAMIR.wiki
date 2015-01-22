Le DAMIR est un jeu de données issu du [[SNIIRAM]].

Il concerne par exemple 7 milliards d'actes (7 083 250 825) pour l'année 2009.

Les informations contenues dans ce jeu de données concernent les trois parties d'un acte médical : patient, médecin et assureur. 

Les actes sont décrits par la nature de la [[prestation]], la [nature de l'assurance](ASU_NAT), [complément d'acte](CPL_COD). Ils sont associés à un [[remboursement]].

Le patient tel qu'on l'imagine est en fait le bénéficiaire de l'acte. Il peut ne pas être l'assuré correspondant à l'acte par exemple s'il est le conjoint ou bien l'enfant de l'assuré. 
La personne remboursée peut aussi ne pas être l'assuré. Il peut par exemple s'agir de son conjoint ou d'une personne morale. La variable [[DRG_AFF_NAT]] porte cette information. 