---
type: "script"
role: "Gère toutes les façons de sortir d'une embuscade"
categorie: "Créatures et robots"
code: "Oui"
---
# MasterAmbushActorScript (script)

Système : [[PNJ et IA]] · Catégorie : [[Scripts - Créatures et robots]]

Gère toutes les façons de sortir d'une embuscade

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Scorchbeast
- Nom interne : `TestScorchBeastAmbushSpawn2` (numéro `00340F6C`)
- Fichier : `papyrus/masterambushactorscript.psc`

> Script that lives on the actor and takes care of all instances of how an actor can come out of idle state while in ambush mode

## Fonctions du moteur appelées

[[objectreference.Activate|Activate]], [[actor.EvaluatePackage|EvaluatePackage]], [[objectreference.getLinkedRef|getLinkedRef]], [[objectreference.GetNthLinkedRef|GetNthLinkedRef]], [[objectreference.GetParentCell|GetParentCell]], [[objectreference.Is3DLoaded|Is3DLoaded]], [[objectreference.IsAPlayer|IsAPlayer]], [[cell.IsAttached|IsAttached]], [[scriptobject.RegisterForHitEvent|RegisterForHitEvent]], `SetValue`, [[scriptobject.UnregisterForAllHitEvents|UnregisterForAllHitEvents]]
