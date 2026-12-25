---
type: "script"
role: "Fait sortir un personnage d'embuscade quand son allié meurt"
categorie: "Créatures et robots"
code: "Oui"
---
# DelayedAmbushScript (script)

Système : [[PNJ et IA]] · Catégorie : [[Scripts - Créatures et robots]]

Fait sortir un personnage d'embuscade quand son allié meurt

- Contient du code : **Oui**
- Certitude : note du développeur
- Fichier : `papyrus/delayedambushscript.psc`

> script for actors who enable and come out of ambush when their linked actor dies (e.g. molerats)

## Fonctions du moteur appelées

[[objectreference.Activate|Activate]], [[objectreference.Disable|Disable]], [[objectreference.Enable|Enable]], [[actor.EvaluatePackage|EvaluatePackage]], [[objectreference.getLinkedRef|getLinkedRef]], [[objectreference.GetNthLinkedRef|GetNthLinkedRef]], [[objectreference.GetParentCell|GetParentCell]], [[objectreference.Is3DLoaded|Is3DLoaded]], [[objectreference.IsAPlayer|IsAPlayer]], [[cell.IsAttached|IsAttached]], [[scriptobject.RegisterForHitEvent|RegisterForHitEvent]], `SetValue`, [[scriptobject.UnregisterForAllHitEvents|UnregisterForAllHitEvents]]
