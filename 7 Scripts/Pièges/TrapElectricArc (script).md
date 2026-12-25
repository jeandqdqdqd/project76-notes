---
type: "script"
role: "Piège à arc électrique"
categorie: "Pièges"
code: "Oui"
---
# TrapElectricArc (script)

Système : [[Combat et armes]] · Catégorie : [[Scripts - Pièges]]

Piège à arc électrique

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Tesla Arc
- Nom interne : `BS023_TrapElectricalArc` (numéro `00605C71`)
- Fichier : `papyrus/trapelectricarc.psc`

> This controls the Electrical Arc Trap which fires electrical bolts It randomly chooses between blind firing or firing at actors in range of it's target The TrapElectricArcTarget Static is intended to be used for this purpose and shows the range. That object can also be scaled and this script will increase the targetting range accordingly. This is to avoid having it try to fire through walls. If it does not have a linkedRef to a firing target it will just fire in a range from itself.

## Fonctions du moteur appelées

`Cast`, [[objectreference.MoveTo|MoveTo]], [[utility.RandomFloat|RandomFloat]]
