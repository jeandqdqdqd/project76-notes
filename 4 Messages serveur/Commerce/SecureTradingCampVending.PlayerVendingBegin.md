---
type: "message"
role: "Prévient que le distributeur est ouvert, avec le nom du vendeur"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 340
aliases: ["SecureTradingCampVending::PlayerVendingBegin"]
---
# SecureTradingCampVending::PlayerVendingBegin

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Prévient que le distributeur est ouvert, avec le nom du vendeur.

- Sens : **Serveur → joueur**
- Numéro : 340
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B0180`
- Vtable IDA : `0x146403040`
- Lit et écrit ses données : `sub_142773FD0`
- Cheat Engine : `Project76Profile.exe+27B0180`

## Données transportées

- `VendingMachineId`
- `SellerName`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
