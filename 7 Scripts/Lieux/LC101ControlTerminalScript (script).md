---
type: "script"
role: "Terminal qui commande les cabanes voisines"
categorie: "Lieux"
code: "Oui"
---
# LC101ControlTerminalScript (script)

Système : [[Monde et lieux]] · Catégorie : [[Scripts - Lieux]]

Terminal qui commande les cabanes voisines

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : [[Control Terminal]]
- Nom interne : `LC101ControlActivator` (numéro `0011C418`)
- Fichier : `papyrus/lc101controlterminalscript.psc`

> Handles the terminal (activator/message box) that controls the player activated elements of the nearby cabins.

## Fonctions du moteur appelées

[[scriptobject.CallFunctionNoWait|CallFunctionNoWait]], [[objectreference.GetDistance|GetDistance]], [[objectreference.getLinkedRef|getLinkedRef]], [[game.GetLocalPlayer|GetLocalPlayer]], [[objectreference.GetRefsLinkedToMe|GetRefsLinkedToMe]], `Play`, [[objectreference.PlayAnimation|PlayAnimation]], [[utility.RandomFloat|RandomFloat]], [[player.ShakeCamera|ShakeCamera]], [[player.ShakeController|ShakeController]], [[utility.Wait|Wait]]
