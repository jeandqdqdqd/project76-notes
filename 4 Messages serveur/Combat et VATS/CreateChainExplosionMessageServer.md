---
type: "message"
role: "Déclenche une explosion en chaîne"
categorie: "Combat et VATS"
sens: "Serveur → joueur"
numero: 406
---
# CreateChainExplosionMessageServer

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Combat et VATS]]

Déclenche une explosion en chaîne.

- Sens : **Serveur → joueur**
- Numéro : 406
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1425FAF20`
- Vtable IDA : `0x1463FE2F0`
- Lit et écrit ses données : `sub_1425FB360`
- Cheat Engine : `Project76Profile.exe+25FAF20`

## Données transportées

- `mOwnerEntityId`
- `mExplodedEntityId`
- `mSpawnEntityId`
- `mOrigin.x`
- `mOrigin.y`
- `mOrigin.z`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
