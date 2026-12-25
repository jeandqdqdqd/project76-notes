---
type: "message"
role: "Prévient qu'une offre est refusée"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 368
aliases: ["SecureTrading::PlayerTradeRejectOffer"]
---
# SecureTrading::PlayerTradeRejectOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Prévient qu'une offre est refusée.

- Sens : **Serveur → joueur**
- Numéro : 368
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AF6D0`
- Vtable IDA : `0x146401D60`
- Lit et écrit ses données : `sub_1427737C0`
- Cheat Engine : `Project76Profile.exe+27AF6D0`

## Données transportées

- `VendorId`
- `ItemServerId`
- `RejectReason`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
