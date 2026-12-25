---
type: "message"
role: "Demande à recycler un objet et à ranger les composants dans la réserve"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 10
aliases: ["PlayerStorageContainer::ScrapItemToStorageContainerMsg"]
---
# PlayerStorageContainer::ScrapItemToStorageContainerMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande à recycler un objet et à ranger les composants dans la réserve.

- Sens : **Joueur → serveur**
- Numéro : 10
- Envoyé par : [[sub_141B12420]]
- Envoi appelé par : `sub_142E7B360`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1461E5DB8`
- Lit et écrit ses données : `sub_141B12220`
- Cheat Engine : `Project76Profile.exe+1B12420`

## Données transportées

- `mSourceContainerEntityId`
- `PlayerStorageContainer::Type`
- `mItemServerHandleId`
- `mCount`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
