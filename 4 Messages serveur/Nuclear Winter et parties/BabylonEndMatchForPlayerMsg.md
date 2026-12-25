---
type: "message"
role: "Donne la fin de partie du joueur et sa raison"
categorie: "Nuclear Winter et parties"
sens: "Serveur → joueur"
numero: 188
---
# BabylonEndMatchForPlayerMsg

Système : [[Événements et modes de jeu]] · Catégorie : [[Messages serveur - Nuclear Winter et parties]]

Donne la fin de partie du joueur et sa raison.

- Sens : **Serveur → joueur**
- Numéro : 188
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : [[sub_142796130]]
- Vtable IDA : `0x14640C138`
- Lit et écrit ses données : `sub_142795F60`
- Cheat Engine : `Project76Profile.exe+2796130`

## Données transportées

- `PlayerAccountId`
- `KillerAccountId`
- `EndMatchReason`
- `TeamGame`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
