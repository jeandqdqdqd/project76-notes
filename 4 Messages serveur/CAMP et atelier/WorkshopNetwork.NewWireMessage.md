---
type: "message"
role: "Demande à poser un câble"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 231
aliases: ["WorkshopNetwork::NewWireMessage"]
---
# WorkshopNetwork::NewWireMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à poser un câble.

- Sens : **Joueur → serveur**
- Numéro : 231
- Envoyé par : [[sub_140F1AA60]]
- Envoi appelé par : `sub_140ECD890`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A690`
- Lit et écrit ses données : `sub_1427BE170`
- Cheat Engine : `Project76Profile.exe+F1AA60`

## Données transportées

- `WorkshopID`
- `ClientReferenceFormID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]], `WorkshopNetwork::PositionInfo`, `WorkshopNetwork::WireInfo`
