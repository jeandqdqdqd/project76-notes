---
type: "script"
role: "Fait exploser une tourelle sabotée"
categorie: "Effets magiques et visuels"
code: "Oui"
---
# hackerTurretSabotageScript (script)

Système : [[Perks, magie et effets]] · Catégorie : [[Scripts - Effets magiques et visuels]]

Fait exploser une tourelle sabotée

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Overlock\_subroutine
- Nom interne : `hackerTurretSabotageEffect` (numéro `0011680E`)
- Fichier : `papyrus/hackerturretsabotagescript.psc`

> Effect run when player sabotages a turret. next time we fire, kaboom.

## Fonctions du moteur appelées

[[objectreference.DamageObject|DamageObject]], [[objectreference.Disable|Disable]], `GetValue`, [[actor.KillSilent|KillSilent]], [[objectreference.PlaceAtMe|PlaceAtMe]], [[scriptobject.RegisterForAnimationEvent|RegisterForAnimationEvent]], `SetValue`
