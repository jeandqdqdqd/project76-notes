---
type: "message"
role: "Annule la demande d'un objet"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 385
aliases: ["SecureTrading::RequestPlayerTradeCancelRequestItem"]
---
# SecureTrading::RequestPlayerTradeCancelRequestItem

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Annule la demande d'un objet.

- Sens : **Joueur → serveur**
- Numéro : 385
- Envoyé par : [[sub_1423DC3F0]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14634D5B0`
- Lit et écrit ses données : `sub_1423DA3C0`
- Cheat Engine : `Project76Profile.exe+23DC3F0`

## Données transportées

- `VendorId`
- `ItemServerId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
