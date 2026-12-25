---
type: "message"
role: "Prévient que l'échange commence"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 96
aliases: ["SecureTrading::PlayerTradeBegin"]
---
# SecureTrading::PlayerTradeBegin

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Prévient que l'échange commence.

- Sens : **Serveur → joueur**
- Numéro : 96
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AE4D0`
- Vtable IDA : `0x1464013F0`
- Lit et écrit ses données : `sub_142773190`
- Cheat Engine : `Project76Profile.exe+27AE4D0`

## Données transportées

- `DestId`
- `SourceId`
- `IsMutualTrade`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
