---
type: "message"
role: "Demande à modifier un objet construit"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 176
aliases: ["WorkshopNetwork::EditItemMessage"]
---
# WorkshopNetwork::EditItemMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à modifier un objet construit.

- Sens : **Joueur → serveur**
- Numéro : 176
- Envoyé par : [[sub_140F1A470]]
- Envoi appelé par : `sub_140F231F0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A190`
- Lit et écrit ses données : `sub_1427BCF30`
- Cheat Engine : `Project76Profile.exe+F1A470`

## Données transportées

- `WorkshopID`
- `ServerItemID`
- `ParentReferenceFormID`
- `NewVariantFormID`
- `TempRefID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]], `WorkshopNetwork::PositionInfo`, `WorkshopNetwork::PlayerSettingsInfo`
