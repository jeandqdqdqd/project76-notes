---
type: "message"
role: "Affiche un objet mis en vente"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 174
aliases: ["SecureTradingCampVending::PlayerVendingCreateOffer"]
---
# SecureTradingCampVending::PlayerVendingCreateOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Affiche un objet mis en vente.

- Sens : **Serveur → joueur**
- Numéro : 174
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AFCC0`
- Vtable IDA : `0x146402580`
- Lit et écrit ses données : `sub_142774140`
- Cheat Engine : `Project76Profile.exe+27AFCC0`

## Données transportées

- `VendorId`
- `ItemServerId`
- `ItemPrice`
- `ItemQuantity`
- `PartialOffer`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
