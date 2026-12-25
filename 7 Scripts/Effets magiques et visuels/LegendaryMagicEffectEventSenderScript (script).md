---
type: "script"
role: "Prévient quand un effet légendaire commence ou finit"
categorie: "Effets magiques et visuels"
code: "Oui"
---
# LegendaryMagicEffectEventSenderScript (script)

Système : [[Perks, magie et effets]] · Catégorie : [[Scripts - Effets magiques et visuels]]

Prévient quand un effet légendaire commence ou finit

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Test\_effect\_mod\_LegendaryWeaponSender
- Nom interne : `TestTemplate_effect_mod_LegendaryWeaponSender` (numéro `001EF486`)
- Fichier : `papyrus/legendarymagiceffecteventsenderscript.psc`

> Sends event through PlayerLegendaryItemScript when magic effect starts and finishes kArgs\[0\] = base MagicEffect this script is attached to kArgs\[1\] = Target Actor kArgs\[2\] = Caster Actor / Aggressor Actor (OnHit) kArgs\[3\] = EventType? (defined in PlayerLegendaryItemScript) iEventType\_Starting, iEventType\_Finishing, iEventType\_OnHit kArgs\[4\] = EventArg1 kArgs\[5\] = EventArg2 kArgs\[6\] = EventArg3

## Fonctions du moteur appelées

[[scriptobject.RegisterForHitEvent|RegisterForHitEvent]], [[scriptobject.UnregisterForAllHitEvents|UnregisterForAllHitEvents]]
