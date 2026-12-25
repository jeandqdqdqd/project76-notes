---
type: "message"
role: "Confirme qu'une offre est acceptée"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 353
aliases: ["SecureTrading::PlayerTradeAcceptOffer"]
---
# SecureTrading::PlayerTradeAcceptOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Confirme qu'une offre est acceptée.

- Sens : **Serveur → joueur**
- Numéro : 353
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AF470`
- Vtable IDA : `0x146401890`
- Lit et écrit ses données : `sub_142772F00`
- Cheat Engine : `Project76Profile.exe+27AF470`

## Données transportées

- `VendorId`
- `ItemServerId`
- `ItemCount`
- `CapsValue`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
