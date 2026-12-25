---
type: "message"
role: "Demande à acheter un objet du distributeur"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 398
aliases: ["SecureTradingCampVending::RequestPlayerVendingAcceptOffer"]
---
# SecureTradingCampVending::RequestPlayerVendingAcceptOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande à acheter un objet du distributeur.

- Sens : **Joueur → serveur**
- Numéro : 398
- Envoyé par : [[sub_1422E4840]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146324AF8`
- Lit et écrit ses données : `sub_1422E2B10`
- Cheat Engine : `Project76Profile.exe+22E4840`

## Données transportées

- `VendingMachineId`
- `ItemServerId`
- `ItemCount`
- `CapsValue`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
