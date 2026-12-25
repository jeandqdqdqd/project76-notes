---
type: "message"
role: "Demande à ranger tous les objets possibles dans la réserve"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 163
aliases: ["PlayerStorageContainer::TransferAllItemsToStorageContainerMsg"]
---
# PlayerStorageContainer::TransferAllItemsToStorageContainerMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande à ranger tous les objets possibles dans la réserve.

- Sens : **Joueur → serveur**
- Numéro : 163
- Envoyé par : [[sub_141B12800]]
- Envoi appelé par : `sub_141B12AF0`<br>`sub_141B12C70`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1461E5E38`
- Lit et écrit ses données : `sub_141B126F0`
- Cheat Engine : `Project76Profile.exe+1B12800`

## Données transportées

- `mSourceContainerEntityId`
- `PlayerStorageContainer::Type`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
