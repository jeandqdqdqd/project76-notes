---
type: "classe"
role: "Demande au serveur d'équiper ou de retirer des objets"
parent: "BaseGameNetworkMessage"
categorie: "Réseau et serveur"
vtable: "0x145ED0360"
serveur: "Message réseau"
---
# BaseRequestEquipUnequipItemsMsg

Système : [[Réseau et serveur]] · Catégorie : [[Classes - Réseau et serveur]]

Demande au serveur d'équiper ou de retirer des objets.

- Vtable IDA : `0x145ED0360`
- Vtable Cheat Engine : `Project76Profile.exe+5ED0360`
- Fonctions dans la vtable : environ 12
- Sûreté de l’explication : D'après le nom

> [!warning] Serveur : Message réseau
> Le serveur décide peut-être de ce point. Le changer dans le jeu local peut ne rien faire.

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
- Enfants (2) : [[RequestEquipItemsMsg]], [[RequestUnequipItemsMsg]]
