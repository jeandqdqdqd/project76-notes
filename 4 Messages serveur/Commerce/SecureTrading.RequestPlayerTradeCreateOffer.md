---
type: "message"
role: "Demande à proposer un objet, avec son prix"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 103
aliases: ["SecureTrading::RequestPlayerTradeCreateOffer"]
---
# SecureTrading::RequestPlayerTradeCreateOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande à proposer un objet, avec son prix.

- Sens : **Joueur → serveur**
- Numéro : 103
- Envoyé par : [[sub_1423DB270]]<br>[[sub_1423DB6C0]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14634E468`
- Lit et écrit ses données : `sub_1423DC8A0`
- Cheat Engine : `Project76Profile.exe+23DB270`

## Données transportées

- `ItemServerId`
- `ItemCount`
- `PartialOffer`
- `CapsValue`
- `BuyerId`
- `SellerId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
