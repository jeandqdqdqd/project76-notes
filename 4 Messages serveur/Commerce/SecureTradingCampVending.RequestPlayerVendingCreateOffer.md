---
type: "message"
role: "Demande à mettre un objet en vente"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 255
aliases: ["SecureTradingCampVending::RequestPlayerVendingCreateOffer"]
---
# SecureTradingCampVending::RequestPlayerVendingCreateOffer

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande à mettre un objet en vente.

- Sens : **Joueur → serveur**
- Numéro : 255
- Envoyé par : [[sub_142087EE0]]<br>[[sub_1422EE0A0]]
- Envoi appelé par : `sub_142079470`<br>`sub_1422E39F0`<br>`sub_1422E42A0`<br>`sub_1422E4690`<br>… (5 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1462C6470`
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

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
- Enfants (1) : [[PlayerDecorating.RequestDisplayDecorateItemInSlot|PlayerDecorating::RequestDisplayDecorateItemInSlot]]
