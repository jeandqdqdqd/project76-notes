---
type: "script"
role: "Remet tout en place après une quête répétable d'allié"
categorie: "Alliés"
code: "Non"
---
# COMP\_RQ\_RestoreScript (script)

Système : [[PNJ et IA]] · Catégorie : [[Scripts - Alliés]]

Remet tout en place après une quête répétable d'allié

- Contient du code : **Non**
- Certitude : note du développeur
- Fichier : `papyrus/comp_rq_restorescript.psc`

> this script should be extended for each COMP\_RQ quest type which will have its own clean up particulars. This script provides functions to be overriding by extended scripts, called by the main COMP\_RQ\_Script Extending scripts should override RestoreQuestCustom(int restoreQuestStage) which happens before calling SetStage to set the stage to current value of COMP\_QuestStage
