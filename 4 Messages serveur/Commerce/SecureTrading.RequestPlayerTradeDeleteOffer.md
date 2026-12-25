---
type: "message"
role: "Demande à retirer une offre"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 333
aliases: ["SecureTrading::RequestPlayerTradeDeleteOffer"]
---
# SecureTrading::RequestPlayerTradeDeleteOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande à retirer une offre.

- Sens : **Joueur → serveur**
- Numéro : 333
- Envoyé par : [[sub_1423DBE80]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14634D230`
- Lit et écrit ses données : `sub_1423DA060`
- Cheat Engine : `Project76Profile.exe+23DBE80`

## Données transportées

- `BuyerId`
- `ItemServerId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
