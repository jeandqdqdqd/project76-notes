---
type: "message"
role: "Prévient qu'un livre ou une note a été lu"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 339
---
# ReadBookEventMessage

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Prévient qu'un livre ou une note a été lu.

- Sens : **Joueur → serveur**
- Numéro : 339
- Envoyé par : [[sub_142A49520]]
- Envoi appelé par : [[sub_1412CF950]]<br>`sub_141E5FE60`<br>`sub_1423BB260`<br>[[sub_142E6D940]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1463FEE30`
- Lit et écrit ses données : `sub_1427A9920`
- Cheat Engine : `Project76Profile.exe+2A49520`

## Données transportées

- `BookRefID`
- `InventoryHandleID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
