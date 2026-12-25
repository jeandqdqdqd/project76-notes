---
type: "message"
role: "Demande à retirer un objet associé à un meuble de rangement"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 126
aliases: ["StashActivatorInteraction::RequestUnassignItem"]
---
# StashActivatorInteraction::RequestUnassignItem

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande à retirer un objet associé à un meuble de rangement.

- Sens : **Joueur → serveur**
- Numéro : 126
- Envoyé par : [[sub_1422EF150]]
- Envoi appelé par : `sub_1422E4980`<br>`sub_1422E4F00`<br>`sub_1422E6FC0`<br>`sub_142E7A760`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146326E18`
- Lit et écrit ses données : `sub_1422EF2B0`
- Cheat Engine : `Project76Profile.exe+22EF150`

## Données transportées

- `InteractRefId`
- `ItemServerId`
- `ItemQuantity`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
