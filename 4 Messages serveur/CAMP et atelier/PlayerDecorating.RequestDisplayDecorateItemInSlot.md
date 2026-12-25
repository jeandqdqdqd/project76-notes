---
type: "message"
role: "Demande à exposer un objet dans une vitrine"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 379
aliases: ["PlayerDecorating::RequestDisplayDecorateItemInSlot"]
---
# PlayerDecorating::RequestDisplayDecorateItemInSlot

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à exposer un objet dans une vitrine.

- Sens : **Joueur → serveur**
- Numéro : 379
- Envoyé par : [[sub_142087EE0]]<br>[[sub_1422EE0A0]]
- Envoi appelé par : `sub_142079470`<br>`sub_1422E39F0`<br>`sub_1422E42A0`<br>`sub_1422E4690`<br>… (5 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1462C69E0`
- Lit et écrit ses données : `sub_1420AA310`
- Cheat Engine : `Project76Profile.exe+2087EE0`

## Données transportées

- `VendingMachineID`
- `ItemServerId`
- `ItemPrice`
- `ItemQuantity`
- `bCreateItemIfMissing`
- `PartialOffer`
- `DecorationRequest`

## Famille

- Parent : [[SecureTradingCampVending.RequestPlayerVendingCreateOffer|SecureTradingCampVending::RequestPlayerVendingCreateOffer]]
- Tous les parents : [[SecureTradingCampVending.RequestPlayerVendingCreateOffer|SecureTradingCampVending::RequestPlayerVendingCreateOffer]], [[BaseGameNetworkMessage]]
