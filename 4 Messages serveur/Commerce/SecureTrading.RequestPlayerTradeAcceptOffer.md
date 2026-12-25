---
type: "message"
role: "Demande à accepter une offre"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 283
aliases: ["SecureTrading::RequestPlayerTradeAcceptOffer"]
---
# SecureTrading::RequestPlayerTradeAcceptOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande à accepter une offre.

- Sens : **Joueur → serveur**
- Numéro : 283
- Envoyé par : [[sub_1423DBAE0]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14634CCC8`
- Lit et écrit ses données : `sub_1423D9B30`
- Cheat Engine : `Project76Profile.exe+23DBAE0`

## Données transportées

- `VendorId`
- `ItemServerId`
- `ItemCount`
- `CapsValue`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
