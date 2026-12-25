---
type: "script"
role: "Test : outil pour vérifier une quête"
categorie: "Quêtes et systèmes du jeu"
code: "Oui"
---
# QuestDebuggerScript (script)

Système : [[Quêtes et dialogues]] · Catégorie : [[Scripts - Quêtes et systèmes du jeu]]

Test : outil pour vérifier une quête

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : [[Daily. Cop a Squatter|Daily: Cop a Squatter]]
- Nom interne : `CBZ03_Deputy` (numéro `00116532`)
- Fichier : `papyrus/questdebuggerscript.psc`

> DebugOnly script (need to compile locally or run with debug archives to access functionality) \*\*\*There are convenience functions you can call on the Player so you don't need to PQIF and call these functions. See PlayerDebugScript\*\*\* You can call the following on this Quest Instance (you'll need to PQIF to run on quest instance in console): Function SetDebugStage(int DebugStage, bool FastFowarding = false) Function MoveActivePlayersTo(ObjectReference RefToMoveTo) Function AddItemToActivePlayers(form FormToAdd) Function SetActorValueOnActivePlayers(ActorValue ActorValueToSet, float ValueToSetTo)
