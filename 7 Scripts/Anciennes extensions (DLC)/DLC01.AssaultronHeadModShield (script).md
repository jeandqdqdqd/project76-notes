---
type: "script"
role: "Gère l'effet « Assaultron Head VFX ». Dans son code : lance ou donne un sort, joue un son ou un effet, fait des dégâts"
categorie: "Anciennes extensions (DLC)"
code: "Oui"
aliases: ["DLC01:AssaultronHeadModShield (script)"]
---
# DLC01:AssaultronHeadModShield (script)

Système : [[Quêtes et dialogues]] · Catégorie : [[Scripts - Anciennes extensions (DLC)]]

Gère l'effet « Assaultron Head VFX ». Dans son code : lance ou donne un sort, joue un son ou un effet, fait des dégâts

- Contient du code : **Oui**
- Certitude : données du jeu
- Quête ou objet lié : Assaultron Head VFX
- Nom interne : `DLC01abAssaultronHeadFXshield` (numéro `0010ECAB`)
- Fichier : `papyrus/dlc01/assaultronheadmodshield.psc`

## Fonctions du moteur appelées

[[actor.AddSpell|AddSpell]], [[objectreference.DamageValue|DamageValue]], [[activemagiceffect.GetTargetActor|GetTargetActor]], [[objectreference.Is3DLoaded|Is3DLoaded]], `Play`, [[scriptobject.RegisterForAnimationEvent|RegisterForAnimationEvent]], [[actor.RemoveSpell|RemoveSpell]], [[actor.SetSubGraphFloatVariable|SetSubGraphFloatVariable]], [[scriptobject.StartTimer|StartTimer]], `Stop`, [[sound.StopInstance|StopInstance]]
