---
type: "script"
role: "Gère les effets d'une créature qui creuse et ressort du sol"
categorie: "Effets magiques et visuels"
code: "Oui"
aliases: ["Creatures:_Default:TunnelingScript (script)"]
---
# Creatures:\_Default:TunnelingScript (script)

Système : [[Perks, magie et effets]] · Catégorie : [[Scripts - Effets magiques et visuels]]

Gère les effets d'une créature qui creuse et ressort du sol

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Molerat Brood Mother Abilities
- Nom interne : `abMoleratBroodMotherRaceEffect` (numéro `003D6B8E`)
- Fichier : `papyrus/creatures/_default/tunnelingscript.psc`

> Handles VFX when a creature goes into and out of the tunneling behavior

## Fonctions du moteur appelées

[[actor.GetSleepState|GetSleepState]], [[objectreference.IsInFaction|IsInFaction]], [[objectreference.PlaceAtMe|PlaceAtMe]], `Play`, [[utility.RandomFloat|RandomFloat]], [[scriptobject.RegisterForAnimationEvent|RegisterForAnimationEvent]], [[actor.SetSubGraphFloatVariable|SetSubGraphFloatVariable]], `Stop`, [[debug.Trace|Trace]], [[scriptobject.UnregisterForAnimationEvent|UnregisterForAnimationEvent]], [[utility.Wait|Wait]]
