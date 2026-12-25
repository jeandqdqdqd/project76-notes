---
type: "script"
role: "Piège à pieux"
categorie: "Pièges"
code: "Oui"
---
# TrapPunji (script)

Système : [[Combat et armes]] · Catégorie : [[Scripts - Pièges]]

Piège à pieux

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Punji Board
- Nom interne : `TrapPunjiSpikeBoard01` (numéro `000992D6`)
- Fichier : `papyrus/trappunji.psc`

> This adds the perk checks for disarm & repair Extends PhysicalTrapHit which handles most of the heavy lifting

## Fonctions du moteur appelées

[[objectreference.BlockActivation|BlockActivation]], [[game.GetLocalPlayer|GetLocalPlayer]], [[actor.HasPerk|HasPerk]], [[objectreference.IsDestroyed|IsDestroyed]], [[scriptobject.RegisterForRemoteEvent|RegisterForRemoteEvent]], [[objectreference.SetActivateTextOverride|SetActivateTextOverride]], [[scriptobject.UnregisterForRemoteEvent|UnregisterForRemoteEvent]]
