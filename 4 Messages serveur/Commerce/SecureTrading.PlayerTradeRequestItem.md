---
type: "message"
role: "Prévient que l'autre joueur demande un objet"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 370
aliases: ["SecureTrading::PlayerTradeRequestItem"]
---
# SecureTrading::PlayerTradeRequestItem

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Prévient que l'autre joueur demande un objet.

- Sens : **Serveur → joueur**
- Numéro : 370
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AFA60`
- Vtable IDA : `0x146402200`
- Lit et écrit ses données : `sub_1427739C0`
- Cheat Engine : `Project76Profile.exe+27AFA60`

## Données transportées

- `VendorId`
- `ItemServerId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
