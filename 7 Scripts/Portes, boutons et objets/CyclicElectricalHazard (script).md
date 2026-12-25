---
type: "script"
role: "Danger électrique qui tire des éclairs en boucle"
categorie: "Portes, boutons et objets"
code: "Oui"
---
# CyclicElectricalHazard (script)

Système : [[Terminaux, portes et activation]] · Catégorie : [[Scripts - Portes, boutons et objets]]

Danger électrique qui tire des éclairs en boucle

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `TrapCyclicElectricalArcVault` (numéro `00041EBF`)
- Fichier : `papyrus/cyclicelectricalhazard.psc`

> This is a traplike object that continually fires electrical bolt like those cast by the TrapElectricalArc It is what is used for the malfunctioning generator in the beginning of Vault 111. It has controls to turn it on/off and and is set up to auto fire from the TrapCyclicaElectricalArc. Like the Electrical Arc it randomly chooses between blind firing or firing at actors in range of it's target The TrapElectricArcTarget Static is intended to be used for this purpose and shows the range. That object can also be scaled and this script will increase the targetting range accordingly. This is to av

## Fonctions du moteur appelées

`Cast`, [[objectreference.MoveTo|MoveTo]], [[utility.RandomFloat|RandomFloat]]
