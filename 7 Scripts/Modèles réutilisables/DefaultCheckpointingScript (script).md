---
type: "script"
role: "Gère les points de reprise d'une quête"
categorie: "Modèles réutilisables"
code: "Oui"
---
# DefaultCheckpointingScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Gère les points de reprise d'une quête

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : [[Test Kurt Quest 02]]
- Nom interne : `DebugKurtQuest02` (numéro `0000F66B`)
- Fichier : `papyrus/defaultcheckpointingscript.psc`

> use for checkpointing quests Hint: you might want to have you main quest script EXTEND this, so you can use a single kmyquest variable in your stage fragments. IF YOU DO, if you have an OnQuestInit() event, you will need to call "Parent.OnQuestInit()" so this script can roll forward to the checkpoints TO SET the check point: function SetCheckpointAV(int newCheckpointValue) sets the checkpoint actor value on the active player TO GET the check point: int function GetCheckpointAV() get the checkpoint actor value on the active player OR you can use value of the CONDITIONAL property: currentCheckpo
