---
type: "message"
role: "Demande à déplacer plusieurs objets d'un coup"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 424
---
# RequestTransferItemBatchMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande à déplacer plusieurs objets d'un coup.

- Sens : **Joueur → serveur**
- Numéro : 424
- Envoyé par : [[sub_142789300]]
- Envoi appelé par : `sub_142E79490`<br>`sub_142E7B540`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464517D0`
- Lit et écrit ses données : `sub_1427A61D0`
- Cheat Engine : `Project76Profile.exe+2789300`

## Données transportées

- `bShouldSendResult`
- `bCreateIfMissing`
- `PlayerEntityId`
- `DestEntityId`
- `Items`
- `StashAccessEntityId`
- `bIsExpectingResult`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
