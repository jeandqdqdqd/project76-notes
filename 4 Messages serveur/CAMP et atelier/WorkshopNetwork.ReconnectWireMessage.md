---
type: "message"
role: "Demande à rebrancher un câble"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 142
aliases: ["WorkshopNetwork::ReconnectWireMessage"]
---
# WorkshopNetwork::ReconnectWireMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à rebrancher un câble.

- Sens : **Joueur → serveur**
- Numéro : 142
- Envoyé par : [[sub_140F1AB20]]
- Envoi appelé par : `sub_140ECD890`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A710`
- Lit et écrit ses données : `sub_1427BE2B0`
- Cheat Engine : `Project76Profile.exe+F1AB20`

## Données transportées

- `WorkshopID`
- `WireID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]], `WorkshopNetwork::PositionInfo`, `WorkshopNetwork::WireInfo`
