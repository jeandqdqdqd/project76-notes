---
type: "message"
role: "Prévient que l'achat a échoué"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 371
aliases: ["SecureTrading::PlayerTradeAcceptFail"]
---
# SecureTrading::PlayerTradeAcceptFail

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Prévient que l'achat a échoué.

- Sens : **Serveur → joueur**
- Numéro : 371
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AF5A0`
- Vtable IDA : `0x146401B90`
- Lit et écrit ses données : `sub_142772DB0`
- Cheat Engine : `Project76Profile.exe+27AF5A0`

## Données transportées

- `FAIL_TYPE`
- `BuyerId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
