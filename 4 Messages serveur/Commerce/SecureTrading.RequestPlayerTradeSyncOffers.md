---
type: "message"
role: "Envoie la liste de ses offres"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 168
aliases: ["SecureTrading::RequestPlayerTradeSyncOffers"]
---
# SecureTrading::RequestPlayerTradeSyncOffers

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Envoie la liste de ses offres.

- Sens : **Joueur → serveur**
- Numéro : 168
- Envoyé par : [[sub_14206EB50]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1462C63F0`
- Lit et écrit ses données : `sub_1427AE860`
- Cheat Engine : `Project76Profile.exe+206EB50`

## Données transportées

- `numOffers`
- `OffersA[offerIdx].VendorId`
- `OffersA[offerIdx].ItemServerId`
- `OffersA[offerIdx].ItemCount`
- `OffersA[offerIdx].CapsValue`
- `OffersA[offerIdx].PartialOffer`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
