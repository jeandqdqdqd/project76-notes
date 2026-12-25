---
type: "message"
role: "Demande quelles constructions sont permises"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 143
aliases: ["WorkshopNetwork::RequestRecipeConditionsMessage"]
---
# WorkshopNetwork::RequestRecipeConditionsMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande quelles constructions sont permises.

- Sens : **Joueur → serveur**
- Numéro : 143
- Envoyé par : [[sub_140F1B120]]
- Envoi appelé par : `sub_1425DDFC0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A890`
- Lit et écrit ses données : `sub_1427BFBC0`
- Cheat Engine : `Project76Profile.exe+F1B120`

## Données transportées

- `WorkshopID`
- `RequestSeqNum`
- `bHasCachedData`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
