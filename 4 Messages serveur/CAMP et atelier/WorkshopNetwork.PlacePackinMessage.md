---
type: "message"
role: "Demande à construire un ensemble d'objets"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 173
aliases: ["WorkshopNetwork::PlacePackinMessage"]
---
# WorkshopNetwork::PlacePackinMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à construire un ensemble d'objets.

- Sens : **Joueur → serveur**
- Numéro : 173
- Envoyé par : [[sub_140F1A290]]
- Envoi appelé par : `sub_140EE4500`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F19F10`
- Lit et écrit ses données : `sub_1427BC960`
- Cheat Engine : `Project76Profile.exe+F1A290`

## Données transportées

- `PlacedPackinFormID`
- `ParentReferenceFormID`
- `ClientReferenceFormID`
- `ScrapToBuildItemID`
- `WorkshopID`
- `Scale`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]], `WorkshopNetwork::PositionInfo`, `WorkshopNetwork::PlayerSettingsInfo`
