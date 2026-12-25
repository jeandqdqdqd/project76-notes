---
type: "script"
role: "Plante Cranberry Sundew"
categorie: "Portes, boutons et objets"
code: "Oui"
---
# CranberrySundewScript (script)

Système : [[Terminaux, portes et activation]] · Catégorie : [[Scripts - Portes, boutons et objets]]

Plante Cranberry Sundew

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `TrapFloraCranberrySundew` (numéro `00246C3B`)
- Fichier : `papyrus/cranberrysundewscript.psc`

> Attaches to TrapFloraCranberrySundew Activator. Changes animation states depending on proximity to player and spawns FX and hazard when Actors are within radius.

## Fonctions du moteur appelées

[[objectreference.GetDistance|GetDistance]], [[game.GetLocalPlayer|GetLocalPlayer]], `Play`, [[objectreference.PlayAnimation|PlayAnimation]], [[utility.RandomFloat|RandomFloat]], [[scriptobject.RegisterForDistanceGreaterThanEvent|RegisterForDistanceGreaterThanEvent]], `Stop`, [[debug.Trace|Trace]], [[utility.Wait|Wait]]
