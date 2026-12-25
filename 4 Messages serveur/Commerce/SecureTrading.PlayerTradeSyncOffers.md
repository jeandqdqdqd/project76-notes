---
type: "message"
role: "Donne la liste des offres à jour"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 117
aliases: ["SecureTrading::PlayerTradeSyncOffers"]
---
# SecureTrading::PlayerTradeSyncOffers

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Donne la liste des offres à jour.

- Sens : **Serveur → joueur**
- Numéro : 117
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AF340`
- Vtable IDA : `0x146401810`
- Lit et écrit ses données : `sub_1427AEE70`
- Cheat Engine : `Project76Profile.exe+27AF340`

## Données transportées

- `SourceId`
- `numOffers`
- `OffersA[offerIdx].VendorId`
- `OffersA[offerIdx].ItemServerId`
- `OffersA[offerIdx].ItemCount`
- `OffersA[offerIdx].CapsValue`
- `OffersA[offerIdx].PartialOffer`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
