---
type: "message"
role: "Prévient que l'achat au distributeur a échoué"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 307
aliases: ["SecureTradingCampVending::PlayerVendingAcceptFail"]
---
# SecureTradingCampVending::PlayerVendingAcceptFail

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Prévient que l'achat au distributeur a échoué.

- Sens : **Serveur → joueur**
- Numéro : 307
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B0050`
- Vtable IDA : `0x146402E80`
- Lit et écrit ses données : `sub_142773BF0`
- Cheat Engine : `Project76Profile.exe+27B0050`

## Données transportées

- `BuyerId`
- `FAIL_TYPE`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
