---
type: "message"
role: "Demande un objet à l'autre joueur"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 34
aliases: ["SecureTrading::RequestPlayerTradeRequestItem"]
---
# SecureTrading::RequestPlayerTradeRequestItem

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande un objet à l'autre joueur.

- Sens : **Joueur → serveur**
- Numéro : 34
- Envoyé par : [[sub_1423DC2F0]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14634D3F0`
- Lit et écrit ses données : `sub_1423DA210`
- Cheat Engine : `Project76Profile.exe+23DC2F0`

## Données transportées

- `VendorId`
- `ItemServerId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
