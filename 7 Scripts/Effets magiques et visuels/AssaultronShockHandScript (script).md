---
type: "script"
role: "Ajoute un effet électrique à la main de l'Assaultron"
categorie: "Effets magiques et visuels"
code: "Oui"
---
# AssaultronShockHandScript (script)

Système : [[Perks, magie et effets]] · Catégorie : [[Scripts - Effets magiques et visuels]]

Ajoute un effet électrique à la main de l'Assaultron

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Assaultron Hand VFX
- Nom interne : `abRobotShockHandLeftFX` (numéro `001A9497`)
- Fichier : `papyrus/assaultronshockhandscript.psc`

> Adds an effect to the hand that is quite shocking! Must be added to each hand seperately

## Fonctions du moteur appelées

[[activemagiceffect.GetTargetActor|GetTargetActor]], [[objectreference.PlaceAtNode|PlaceAtNode]], `Play`, [[scriptobject.RegisterForAnimationEvent|RegisterForAnimationEvent]], `Stop`, [[sound.StopInstance|StopInstance]], [[scriptobject.UnregisterForAnimationEvent|UnregisterForAnimationEvent]], [[utility.Wait|Wait]]
