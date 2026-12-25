---
type: "script"
role: "Animation du vendeur légendaire"
categorie: "Portes, boutons et objets"
code: "Oui"
aliases: ["Objects:LGVAnimController (script)"]
---
# Objects:LGVAnimController (script)

Système : [[Terminaux, portes et activation]] · Catégorie : [[Scripts - Portes, boutons et objets]]

Animation du vendeur légendaire

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Legendary Exchange
- Nom interne : `LGV01_VendingMachine_TheRustyPick` (numéro `0059C89F`)
- Fichier : `papyrus/objects/lgvanimcontroller.psc`

> 2-State Animation State Machine driven through activating the LGV and exiting it's Vending Menu.

## Fonctions du moteur appelées

[[game.GetLocalPlayer|GetLocalPlayer]], [[objectreference.IsAPlayer|IsAPlayer]], [[objectreference.PlayAnimation|PlayAnimation]], [[scriptobject.RegisterForMenuOpenCloseEvent|RegisterForMenuOpenCloseEvent]], [[scriptobject.SendRMIToServer|SendRMIToServer]]
