---
type: "message"
role: "Réserve les objets avant de tout réparer"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 329
aliases: ["WorkshopNetwork::ReserveForRepairAllMessage"]
---
# WorkshopNetwork::ReserveForRepairAllMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Réserve les objets avant de tout réparer.

- Sens : **Joueur → serveur**
- Numéro : 329
- Envoyé par : [[sub_140F1AC00]]
- Envoi appelé par : `sub_141D304D0`<br>`sub_1424C2310`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A010`
- Lit et écrit ses données : `sub_1427BCDD0`
- Cheat Engine : `Project76Profile.exe+F1AC00`
- Nom trouvé dans le code : `WorkshopNetwork::RequestReserveForRepairAll`

## Données transportées

- `WorkshopID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
