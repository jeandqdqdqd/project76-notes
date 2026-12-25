---
type: "classe"
role: "Appelle une fonction de script à travers le réseau"
parent: "BaseGameNetworkMessage"
categorie: "Réseau et serveur"
vtable: "0x14640F8F8"
serveur: "Message réseau"
---
# ScriptRMIMsg

Système : [[Réseau et serveur]] · Catégorie : [[Classes - Réseau et serveur]]

Appelle une fonction de script à travers le réseau.

- Vtable IDA : `0x14640F8F8`
- Vtable Cheat Engine : `Project76Profile.exe+640F8F8`
- Fonctions dans la vtable : environ 12
- Sûreté de l’explication : D'après le nom

> [!warning] Serveur : Message réseau
> Le serveur décide peut-être de ce point. Le changer dans le jeu local peut ne rien faire.

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
- Enfants (2) : [[ScriptRMIMsgToClient]], [[ScriptRMIMsgToServer]]
