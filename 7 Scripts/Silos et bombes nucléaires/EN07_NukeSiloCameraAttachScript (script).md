---
type: "script"
role: "Effet de caméra qui monte en puissance dans le silo nucléaire"
categorie: "Silos et bombes nucléaires"
code: "Oui"
---
# EN07\_NukeSiloCameraAttachScript (script)

Système : [[Événements et modes de jeu]] · Catégorie : [[Scripts - Silos et bombes nucléaires]]

Effet de caméra qui monte en puissance dans le silo nucléaire

- Contient du code : **Oui**
- Certitude : note du développeur
- Fichier : `papyrus/en07_nukesilocameraattachscript.psc`

> Attaches a camera attach fx based on the property set in the reference and then increments a var to ramp the FX's toggle over time

## Fonctions du moteur appelées

[[game.GetLocalPlayer|GetLocalPlayer]], [[objectreference.GetParentCell|GetParentCell]], `Play`, [[actor.SetSubGraphFloatVariable|SetSubGraphFloatVariable]], `Stop`
