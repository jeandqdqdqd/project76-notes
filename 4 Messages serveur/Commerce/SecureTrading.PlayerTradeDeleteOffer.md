---
type: "message"
role: "Retire une offre"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 322
aliases: ["SecureTrading::PlayerTradeDeleteOffer"]
---
# SecureTrading::PlayerTradeDeleteOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Retire une offre.

- Sens : **Serveur → joueur**
- Numéro : 322
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AF800`
- Vtable IDA : `0x146401FC0`
- Lit et écrit ses données : `sub_1427734F0`
- Cheat Engine : `Project76Profile.exe+27AF800`

## Données transportées

- `VendorId`
- `ItemServerId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
