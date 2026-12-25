---
type: "message"
role: "Prévient que l'invitation à échanger a expiré"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 196
aliases: ["SecureTrading::PlayerTradeInviteTimeout"]
---
# SecureTrading::PlayerTradeInviteTimeout

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Prévient que l'invitation à échanger a expiré.

- Sens : **Serveur → joueur**
- Numéro : 196
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AE600`
- Vtable IDA : `0x146401660`
- Lit et écrit ses données : `sub_142773660`
- Cheat Engine : `Project76Profile.exe+27AE600`

## Données transportées

- `DestId`
- `SourceId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
