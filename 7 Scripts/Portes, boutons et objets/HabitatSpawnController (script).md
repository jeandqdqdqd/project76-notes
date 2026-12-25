---
type: "script"
role: "Fait sortir des créatures de leur nid quand on approche"
categorie: "Portes, boutons et objets"
code: "Oui"
---
# HabitatSpawnController (script)

Système : [[Terminaux, portes et activation]] · Catégorie : [[Scripts - Portes, boutons et objets]]

Fait sortir des créatures de leur nid quand on approche

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Beaver Dam
- Nom interne : `BeaverDam` (numéro `0000412E`)
- Fichier : `papyrus/habitatspawncontroller.psc`

> handles spawning creatures from habitats when they are approached, attacked, or destroyed

## Fonctions du moteur appelées

[[objectreference.Enable|Enable]], [[game.GetAggressionAV|GetAggressionAV]], [[debug.OpenUserLog|OpenUserLog]], [[objectreference.PlaceActorAtMe|PlaceActorAtMe]], [[objectreference.SetLinkedRef|SetLinkedRef]], `SetValue`, [[actor.StartCombat|StartCombat]], [[debug.TraceUser|TraceUser]], [[utility.Wait|Wait]]
