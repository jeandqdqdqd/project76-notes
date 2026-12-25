---
type: "message"
role: "Demande à refuser une offre"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 337
aliases: ["SecureTrading::RequestPlayerTradeRejectOffer"]
---
# SecureTrading::RequestPlayerTradeRejectOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande à refuser une offre.

- Sens : **Joueur → serveur**
- Numéro : 337
- Envoyé par : [[sub_1423DBD70]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14634CFC0`
- Lit et écrit ses données : `sub_1423D9E10`
- Cheat Engine : `Project76Profile.exe+23DBD70`

## Données transportées

- `VendorId`
- `ItemServerId`
- `RejectReason`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
