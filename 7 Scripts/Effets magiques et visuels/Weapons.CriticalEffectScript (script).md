---
type: "script"
role: "Joue un effet visuel à la mort par coup critique"
categorie: "Effets magiques et visuels"
code: "Oui"
aliases: ["Weapons:CriticalEffectScript (script)"]
---
# Weapons:CriticalEffectScript (script)

Système : [[Perks, magie et effets]] · Catégorie : [[Scripts - Effets magiques et visuels]]

Joue un effet visuel à la mort par coup critique

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : [[Critical Plasma Hit]]
- Nom interne : `Generic_Weapon_CritPlasmaEffect` (numéro `005DCA57`)
- Fichier : `papyrus/weapons/criticaleffectscript.psc`

> When the actor that has this effect on it dies, we play 'TargetEffectShader' on the actor for 'EffectTimeLength', delete the actor, and spawn 'ContainerToDrop' at the place he died.

## Fonctions du moteur appelées

[[activemagiceffect.GetCasterActor|GetCasterActor]], [[game.GetGameSettingBool|GetGameSettingBool]], [[actor.IsDead|IsDead]], [[debug.Trace|Trace]], [[actor.TriggerCriticalEffect|TriggerCriticalEffect]]
