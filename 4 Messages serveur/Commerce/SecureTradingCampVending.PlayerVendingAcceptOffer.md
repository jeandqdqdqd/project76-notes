---
type: "message"
role: "Confirme l'achat au distributeur"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 3
aliases: ["SecureTradingCampVending::PlayerVendingAcceptOffer"]
---
# SecureTradingCampVending::PlayerVendingAcceptOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Confirme l'achat au distributeur.

- Sens : **Serveur → joueur**
- Numéro : 3
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AFF20`
- Vtable IDA : `0x146402B80`
- Lit et écrit ses données : `sub_142773D40`
- Cheat Engine : `Project76Profile.exe+27AFF20`

## Données transportées

- `VendingMachineId`
- `ItemServerId`
- `ItemCount`
- `CapsValue`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
