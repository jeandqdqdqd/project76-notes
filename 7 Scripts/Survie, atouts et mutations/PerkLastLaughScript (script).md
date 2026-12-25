---
type: "script"
role: "Atout Last Laugh : lâche une grenade à la mort du joueur"
categorie: "Survie, atouts et mutations"
code: "Oui"
---
# PerkLastLaughScript (script)

Système : [[Joueur]] · Catégorie : [[Scripts - Survie, atouts et mutations]]

Atout Last Laugh : lâche une grenade à la mort du joueur

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Last Laugh Script
- Nom interne : `AbPerkLastLaugh_ScriptEffect` (numéro `00391F21`)
- Fichier : `papyrus/perklastlaughscript.psc`

> Effect script for the Last Laugh perk to automatically drop a grenade on the perk-owner's death.

## Fonctions du moteur appelées

[[objectreference.GetItemFormsWithKeywords|GetItemFormsWithKeywords]], [[actor.IsEquipped|IsEquipped]], [[objectreference.IsLocalPlayer|IsLocalPlayer]], [[scriptobject.RegisterForRemoteEvent|RegisterForRemoteEvent]], [[game.ShowPerkVaultBoyOnHUD|ShowPerkVaultBoyOnHUD]]
