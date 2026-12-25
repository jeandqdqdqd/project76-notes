---
type: "message"
role: "Prévient que la demande d'un objet est annulée"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 129
aliases: ["SecureTrading::PlayerTradeCancelRequestItem"]
---
# SecureTrading::PlayerTradeCancelRequestItem

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Prévient que la demande d'un objet est annulée.

- Sens : **Serveur → joueur**
- Numéro : 129
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AFB90`
- Vtable IDA : `0x1464023C0`
- Lit et écrit ses données : `sub_142773390`
- Cheat Engine : `Project76Profile.exe+27AFB90`

## Données transportées

- `VendorId`
- `ItemServerId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
