---
type: "message"
role: "Change le nom, l'icône ou la visibilité d'un CAMP"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 267
---
# RequestCampSlotUpdateMsg

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Change le nom, l'icône ou la visibilité d'un CAMP.

- Sens : **Joueur → serveur**
- Numéro : 267
- Envoyé par : [[sub_141853650]]<br>[[sub_141853A70]]<br>[[sub_141858630]]
- Envoi appelé par : `sub_141852140`<br>`sub_141852EF0`<br>`sub_141852FB0`<br>`sub_141861F10`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1461A95A8`
- Lit et écrit ses données : `sub_1427AA960`
- Cheat Engine : `Project76Profile.exe+1853650`

## Données transportées

- `SlotID`
- `IsPublic`
- `CustomName`
- `CustomIconIndex`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
