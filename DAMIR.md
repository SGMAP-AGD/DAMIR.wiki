Le DAMIR est un jeu de données issu du [[SNIIRAM]].

Il a donnée lieu à plusieurs ouvertures de données : [[fichier N]], [[fichier R]] et [[OpenDamir]]. Ces ouvertures respectent les [[enjeux et contraintes de l'ouverture de données]].

# Les acteurs du remboursemenent

Les informations contenues dans ce jeu de données concernent les trois parties, les trois acteurs du remboursement d'un acte médical : patient, professionnel de santé et assureur. 

![schema](https://github.com/SGMAP-AGD/DAMIR/blob/master/image_wiki/schema_acte.png)

## Actes

Les actes sont décrits par la nature de la [[prestation]], la [nature de l'assurance](ASU_NAT), [complément d'acte](CPL_COD). Ils sont associés à un [[remboursement]].

## Patients

Le patient tel qu'on l'imagine est **le bénéficiaire** de l'acte. On peut connaitre son age, son sexe, s'il est bénéficiaire de la CMU et son lieu de résidence.
Les informations sur le remboursement (voir plus loin) peuvent aussi donner des informations sur le bénéficiaire, en particulier pour ce qui est des motifs d'exonération.

 Il peut ne pas être **l'assuré** correspondant à l'acte par exemple s'il est le conjoint ou bien l'enfant de l'assuré. Le lien entre le bénéficiaire et l'assuré est marqué par ce qu'on appelle la [qualité du bénéficiaire](BEN_QLT_COD). 
Les informations sur le remboursement (voir plus loin) peuvent aussi donner des informations sur l'assuré.

**La personne remboursée** peut aussi ne pas être l'assuré. Il peut par exemple s'agir de son conjoint ou d'une personne morale. [Une variable](DRG_AFF_NAT) précise qui est le bénéficiaire. 

## Professionnel de santé

Il y en fait deux professionnels de santé qui peuvent intervenir dans un acte médical. Il y a toujours un exécutant, qui réalise l'acte et parfois (souvent) un prescripteur qui le prescrit. La délivrance d'un médicament par exemple est exécute par un pharmacien et prescrite par un médecin.

Le professionnel de santé est décrit pas sa [catégorie](PSE_ACT_CAT), sa [spécialité](PSE_ACT_SNDS), son [statut juridique](PSE_STJ_SNDS) et sa localisation.

Le professionnel de santé peut aussi être un établissement. Dans ce cas, on a des informations sur 
* son [type d'établissement](ETE_TYP_SNDS)
* sa [catégorie](ETE_CAT_SNDS)
* le [mode de fixation des tarifs](MFT_COD)
* le [mode de traitement](MDT_TYP_COD) et la [discipline](DDP_SPE_COD) de prestation relative à l'acte
* un [indicateur de tarification à l'activité](ETE_IND_TAA)

## Assureur

L'assureur n'est pas toujours le même, il dépend de la caisse d'affiliation. Il y a aussi une distinction entre régime général et section locale mutualiste ([SLM](https://github.com/SGMAP-AGD/DAMIR/wiki/Top-Sections-Locales-Mutualistes)).





