---
type: "message"
role: "Demande à recycler un objet construit"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 208
aliases: ["WorkshopNetwork::ScrapItemMessage"]
---
# WorkshopNetwork::ScrapItemMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à recycler un objet construit.

- Sens : **Joueur → serveur**
- Numéro : 208
- Envoyé par : [[sub_140F1A7D0]]
- Envoi appelé par : `sub_140ED3330`<br>[[sub_140F29410]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A290`
- Lit et écrit ses données : `sub_1427BD490`
- Cheat Engine : `Project76Profile.exe+F1A7D0`

## Données transportées

- `bFreeScrap`
- `ItemID`
- `WorkshopID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
