---
type: "message"
role: "Retire un objet de la vente"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 120
aliases: ["SecureTradingCampVending::PlayerVendingRemoveOffer"]
---
# SecureTradingCampVending::PlayerVendingRemoveOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Retire un objet de la vente.

- Sens : **Serveur → joueur**
- Numéro : 120
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AFDF0`
- Vtable IDA : `0x146402920`
- Lit et écrit ses données : `sub_142774460`
- Cheat Engine : `Project76Profile.exe+27AFDF0`

## Données transportées

- `VendorId`
- `ItemServerId`
- `ItemQuantity`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
