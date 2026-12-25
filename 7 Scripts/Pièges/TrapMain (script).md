---
type: "script"
role: "Base de la plupart des pièges"
categorie: "Pièges"
code: "Oui"
---
# TrapMain (script)

Système : [[Combat et armes]] · Catégorie : [[Scripts - Pièges]]

Base de la plupart des pièges

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Powered Spring Trap
- Nom interne : `WorkshopTrapPoweredSpring01` (numéro `003A91EC`)
- Fichier : `papyrus/trapmain.psc`

> This is the core script that controls the logic of most traps traps extend this and replace the Local functions as necessary, most often the LocalFireTrap() This extends the new TrapBase to allow for easier animation calls and centralized traces If you plan on extending this script, look at the bottom for the Local Functions that are intended to be replaced. It is likely not necessary to replace all of them, but they are what has come up in the past as needed or anticipated in some case.

## Fonctions du moteur appelées

[[objectreference.PlayAnimation|PlayAnimation]], [[debug.Trace|Trace]]
