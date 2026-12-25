---
type: "script"
role: "Partie du piège lance-flammes qui tire"
categorie: "Pièges"
code: "Oui"
---
# TrapFlamethrowerDummy (script)

Système : [[Combat et armes]] · Catégorie : [[Scripts - Pièges]]

Partie du piège lance-flammes qui tire

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `WL019_TrapFlamethrowerDummyCaster` (numéro `005A0380`)
- Fichier : `papyrus/trapflamethrowerdummy.psc`

> This script is on the TrapFlameThrowerDummyCaster objects The auto cast the spell and the nif contains the necessary Nodes to do so They do NOT extend any of the 'normal' Trap Scripts The TrapFlamethrower handles the sound, as it has two nozzles and we don't want to blow the sound buffer

## Fonctions du moteur appelées

`Cast`, [[objectreference.InterruptCast|InterruptCast]], [[objectreference.Is3DLoaded|Is3DLoaded]]
