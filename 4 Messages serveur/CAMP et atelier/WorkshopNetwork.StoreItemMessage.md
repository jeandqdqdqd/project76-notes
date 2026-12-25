---
type: "message"
role: "Demande à ranger un objet construit"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 233
aliases: ["WorkshopNetwork::StoreItemMessage"]
---
# WorkshopNetwork::StoreItemMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à ranger un objet construit.

- Sens : **Joueur → serveur**
- Numéro : 233
- Envoyé par : [[sub_140F1A8C0]]
- Envoi appelé par : `sub_140F28D40`<br>[[sub_140F29410]]<br>`sub_140F29840`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A390`
- Lit et écrit ses données : `sub_1427BD750`
- Cheat Engine : `Project76Profile.exe+F1A8C0`

## Données transportées

- `WorkshopID`
- `ItemID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
