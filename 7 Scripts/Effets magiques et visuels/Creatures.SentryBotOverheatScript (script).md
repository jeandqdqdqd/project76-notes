---
type: "script"
role: "Fait chauffer le robot sentinelle quand il bouge"
categorie: "Effets magiques et visuels"
code: "Oui"
aliases: ["Creatures:SentryBotOverheatScript (script)"]
---
# Creatures:SentryBotOverheatScript (script)

Système : [[Perks, magie et effets]] · Catégorie : [[Scripts - Effets magiques et visuels]]

Fait chauffer le robot sentinelle quand il bouge

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Sentry Bot Overheat Effect
- Nom interne : `DLC01abSentryBotOverheatEffect` (numéro `0010FBFF`)
- Fichier : `papyrus/creatures/sentrybotoverheatscript.psc`

> When the SentryBot moves, his 'heat' value rises. Once above a certain value, he 'overheats' for a short time.

## Fonctions du moteur appelées

[[scriptobject.CancelTimer|CancelTimer]], `Play`, [[actor.PlayIdle|PlayIdle]], [[actor.PlaySubGraphAnimation|PlaySubGraphAnimation]], `Stop`, [[sound.StopInstance|StopInstance]], [[debug.Trace|Trace]]
