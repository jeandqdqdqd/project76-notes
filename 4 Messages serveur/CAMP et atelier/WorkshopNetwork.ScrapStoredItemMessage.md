---
type: "message"
role: "Demande à recycler un objet rangé"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 384
aliases: ["WorkshopNetwork::ScrapStoredItemMessage"]
---
# WorkshopNetwork::ScrapStoredItemMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à recycler un objet rangé.

- Sens : **Joueur → serveur**
- Numéro : 384
- Envoyé par : [[sub_140F1A850]]
- Envoi appelé par : `sub_140F238D0`<br>`sub_140F29590`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A310`
- Lit et écrit ses données : `sub_1427BD630`
- Cheat Engine : `Project76Profile.exe+F1A850`

## Données transportées

- `WorkshopID`
- `ItemID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
