---
type: "message"
role: "Demande à modifier un objet sans le déplacer"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 93
aliases: ["WorkshopNetwork::EditItemInPlaceMessage"]
---
# WorkshopNetwork::EditItemInPlaceMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à modifier un objet sans le déplacer.

- Sens : **Joueur → serveur**
- Numéro : 93
- Envoyé par : [[sub_140F1A600]]
- Envoi appelé par : `sub_14243D9B0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A210`
- Lit et écrit ses données : `sub_1427BD1D0`
- Cheat Engine : `Project76Profile.exe+F1A600`

## Données transportées

- `WorkshopID`
- `ServerItemID`
- `ModToApplyFormID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
