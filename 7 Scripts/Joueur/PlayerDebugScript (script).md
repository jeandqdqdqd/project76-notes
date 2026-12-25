---
type: "script"
role: "Fonctions de test sur le joueur"
categorie: "Joueur"
code: "Oui"
---
# PlayerDebugScript (script)

Système : [[Joueur]] · Catégorie : [[Scripts - Joueur]]

Fonctions de test sur le joueur

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `Player` (numéro `00000007`)
- Fichier : `papyrus/playerdebugscript.psc`

> debugging functions Server functions: Server Function AddPlayerToQuest(Quest QuestToAddPlayerTo) ; this will add the player to first found instance of quest the player isn't already on Server Function SetDebugQuest(Quest QuestToDebug) ;this will let you skip the QuestToDebug parms on the other functions Server Function SetDebugInstanceIndex(int InstanceToDebug) ;if you need more than the first instance Server Function SetDebugStage(int StageToSet = 0, Quest QuestToDebug = none, bool FastForward = False) Server Function FastForwardToDebugStage(int StageToSet = 0, Quest QuestToDebug = none) Serv

## Fonctions du moteur appelées

[[objectreference.GetAngleX|GetAngleX]], [[objectreference.GetAngleY|GetAngleY]], [[objectreference.GetAngleZ|GetAngleZ]], [[objectreference.GetHeadingAngle|GetHeadingAngle]], [[objectreference.SetAngle|SetAngle]], [[game.warning|warning]]
