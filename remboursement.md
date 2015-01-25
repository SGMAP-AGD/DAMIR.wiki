Le remboursement de l'assurance maladie se fait à partir d'un calcul établi sur 

[« Remboursement sécu » par Chatsam — Travail personnel. Sous licence CC BY-SA 3.0 via Wikimedia Commons - http://commons.wikimedia.org/wiki/File:Remboursement_s%C3%A9cu.png#mediaviewer/File:Remboursement_s%C3%A9cu.png](http://fr.wikipedia.org/wiki/Ticket_mod%C3%A9rateur#mediaviewer/File:Remboursement_s%C3%A9cu.png)

![« Remboursement sécu » par Chatsam — Travail personnel. Sous licence CC BY-SA 3.0 via Wikimedia Commons - http://commons.wikimedia.org/wiki/File:Remboursement_s%C3%A9cu.png#mediaviewer/File:Remboursement_s%C3%A9cu.png](http://fr.wikipedia.org/wiki/Ticket_mod%C3%A9rateur#mediaviewer/File:Remboursement_s%C3%A9cu.png)

![test2](http://fr.wikipedia.org/wiki/Ticket_mod%C3%A9rateur#mediaviewer/File:Remboursement_s%C3%A9cu.png)


> On a bien PRS_PAI_MNT = PRS_RMB_BASE + PRS_DEP_MNT ?

La variable PRS_DEP_MNT correspond aux dépassements d'HONORAIRES.
Donc PRS_PAI_MNT=PRS_RMB_BASE + PRS_DEP_MNT  n'est valable que sur ce champs.

Par exemple, pour l'optique, PRS_DEP_MNT=0
Par contre, PRS_PAI_MNT comprend bien les dépassements.
Il est possible de calculer ce dépassement par PRS_PAI_MNT-PRS_RMB_BASE