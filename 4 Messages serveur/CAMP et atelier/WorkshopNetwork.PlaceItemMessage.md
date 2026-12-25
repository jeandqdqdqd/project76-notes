---
type: "message"
role: "Demande à construire un objet"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 144
aliases: ["WorkshopNetwork::PlaceItemMessage"]
---
# WorkshopNetwork::PlaceItemMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à construire un objet.

- Sens : **Joueur → serveur**
- Numéro : 144
- Envoyé par : [[sub_140F1A0D0]]
- Envoi appelé par : `sub_140EE4500`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F19E90`
- Lit et écrit ses données : `sub_1427BC570`
- Cheat Engine : `Project76Profile.exe+F1A0D0`

## Données transportées

- `WorkshopItemID`
- `WorkshopID`
- `PlacedItemFormID`
- `ParentReferenceFormID`
- `ClientReferenceFormID`
- `ScrapToBuildItemID`
- `Scale`
- `ItemCount`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]], `WorkshopNetwork::PositionInfo`, `WorkshopNetwork::PlayerSettingsInfo`
