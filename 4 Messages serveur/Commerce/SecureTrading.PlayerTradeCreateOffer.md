---
type: "message"
role: "Affiche une nouvelle offre"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 295
aliases: ["SecureTrading::PlayerTradeCreateOffer"]
---
# SecureTrading::PlayerTradeCreateOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Affiche une nouvelle offre.

- Sens : **Serveur → joueur**
- Numéro : 295
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AE730`
- Vtable IDA : `0x1462C6058`
- Lit et écrit ses données : `sub_1420A9FE0`
- Cheat Engine : `Project76Profile.exe+27AE730`

## Données transportées

- `VendorId`
- `ItemServerId`
- `ItemCount`
- `CapsValue`
- `PartialOffer`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
