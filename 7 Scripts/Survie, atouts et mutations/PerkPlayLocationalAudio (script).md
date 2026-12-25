---
type: "script"
role: "Lance un sort quand on l'active"
categorie: "Survie, atouts et mutations"
code: "Oui"
---
# PerkPlayLocationalAudio (script)

Système : [[Joueur]] · Catégorie : [[Scripts - Survie, atouts et mutations]]

Lance un sort quand on l'active

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Caps Stash
- Nom interne : `CUT_loot_capsStash_tin_DONOTPLACE` (numéro `0003000C`)
- Fichier : `papyrus/perkplaylocationalaudio.psc`

> Cast a spell when this object is activated.

## Fonctions du moteur appelées

[[math.abs|abs]], [[scriptobject.CancelTimer|CancelTimer]], [[utility.GetCurrentRealTime|GetCurrentRealTime]], [[game.GetLocalPlayer|GetLocalPlayer]], [[objectreference.GetPositionX|GetPositionX]], [[objectreference.GetPositionY|GetPositionY]], [[objectreference.GetPositionZ|GetPositionZ]], [[actor.HasPerk|HasPerk]], [[objectreference.IsDisabled|IsDisabled]], `Play`, [[math.sqrt|sqrt]], [[scriptobject.StartTimer|StartTimer]]
