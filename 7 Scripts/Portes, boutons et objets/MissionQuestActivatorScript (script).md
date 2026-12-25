---
type: "script"
role: "Objet commun à activer dans les missions"
categorie: "Portes, boutons et objets"
code: "Oui"
---
# MissionQuestActivatorScript (script)

Système : [[Terminaux, portes et activation]] · Catégorie : [[Scripts - Portes, boutons et objets]]

Objet commun à activer dans les missions

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `E08B_MissionActivator` (numéro `0064BAC5`)
- Fichier : `papyrus/missionquestactivatorscript.psc`

> Script for a shared activator used by Mission Quests. Handles frequently-used client-side functionality, like playing sound effects, adding and removing music overrides, and handling imagespaces during exits.

## Fonctions du moteur appelées

[[musictype.Add|Add]], `Apply`, [[scriptobject.CancelTimer|CancelTimer]], [[game.GetLocalPlayer|GetLocalPlayer]], `Play`, [[imagespacemodifier.PopTo|PopTo]], `Remove`, [[scriptobject.SendRMIToServer|SendRMIToServer]], [[scriptobject.StartTimer|StartTimer]], `Stop`, [[utility.Wait|Wait]]
