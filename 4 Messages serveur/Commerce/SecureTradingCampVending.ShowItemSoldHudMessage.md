---
type: "message"
role: "Affiche qu'un objet du joueur a été vendu"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 387
aliases: ["SecureTradingCampVending::ShowItemSoldHudMessage"]
---
# SecureTradingCampVending::ShowItemSoldHudMessage

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Affiche qu'un objet du joueur a été vendu.

- Sens : **Serveur → joueur**
- Numéro : 387
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B0890`
- Vtable IDA : `0x146403490`
- Lit et écrit ses données : `sub_1427B0600`
- Cheat Engine : `Project76Profile.exe+27B0890`

## Données transportées

- `_BuyerID`
- `_ItemBaseObjID`
- `_ItemSoldCount`
- `hasInstanceData`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
