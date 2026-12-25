---
type: "script"
role: "Écoute les événements des effets légendaires"
categorie: "Effets magiques et visuels"
code: "Oui"
---
# LegendaryMagicEffectEventListenScript (script)

Système : [[Perks, magie et effets]] · Catégorie : [[Scripts - Effets magiques et visuels]]

Écoute les événements des effets légendaires

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Test\_effect\_mod\_LegendaryWeaponReceiver
- Nom interne : `TestTemplate_effect_mod_LegendaryWeaponListener` (numéro `001EF488`)
- Fichier : `papyrus/legendarymagiceffecteventlistenscript.psc`

> Listens to events from PlayerLegendaryItemScript originating from LegendaryMagicEffectEventSenderScript Extend this script, and reimplement "HandleEvent()" function

## Fonctions du moteur appelées

[[activemagiceffect.GetTargetActor|GetTargetActor]], [[scriptobject.RegisterForCustomEvent|RegisterForCustomEvent]], [[scriptobject.UnregisterForCustomEvent|UnregisterForCustomEvent]]
