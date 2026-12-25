---
type: "message"
role: "Prévient qu'un objet est entré ou sorti du rangement"
categorie: "CAMP et atelier"
sens: "Serveur → joueur"
numero: 261
aliases: ["WorkshopNetwork::StoredItemTransactionMessage"]
---
# WorkshopNetwork::StoredItemTransactionMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Prévient qu'un objet est entré ou sorti du rangement.

- Sens : **Serveur → joueur**
- Numéro : 261
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427C0CD0`
- Vtable IDA : `0x14640D958`
- Lit et écrit ses données : `sub_1427C0B30`
- Cheat Engine : `Project76Profile.exe+27C0CD0`

## Données transportées

- `WorkshopID`
- `StoredItemID`
- `Stored`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
