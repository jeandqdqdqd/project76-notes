---
type: "script"
role: "Ouvre la création du visage quand le joueur s'assoit"
categorie: "Début du jeu et tutoriel"
code: "Oui"
---
# CharGenFaceChairScript (script)

Système : [[Joueur]] · Catégorie : [[Scripts - Début du jeu et tutoriel]]

Ouvre la création du visage quand le joueur s'assoit

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : CharGen WakeUp
- Nom interne : `CharGenCreateCharacter` (numéro `00295A58`)
- Fichier : `papyrus/chargenfacechairscript.psc`

> Handles tracking when the player enters/exits the Face Gen furniture, as well as when to actually show the Race Menu itself.

## Fonctions du moteur appelées

`AddKeyword`, `Apply`, [[actor.ChangeAnimFaceArchetype|ChangeAnimFaceArchetype]], [[actor.EquipItem|EquipItem]], [[objectreference.getLinkedRef|getLinkedRef]], [[game.GetLocalPlayer|GetLocalPlayer]], [[soundcategory.Mute|Mute]], `Play`, [[game.PlayBink|PlayBink]], [[scriptobject.RegisterForRemoteEvent|RegisterForRemoteEvent]], `Remove`, [[scriptobject.SendRMIToServer|SendRMIToServer]], [[actor.SetHasCharGenSkeleton|SetHasCharGenSkeleton]], [[player.ShowRaceMenu|ShowRaceMenu]], [[actor.UnequipItem|UnequipItem]], [[soundcategory.UnMute|UnMute]], [[scriptobject.UnregisterForRemoteEvent|UnregisterForRemoteEvent]], [[utility.Wait|Wait]]
