---
type: "message"
role: "Transporte la voix d'un joueur"
categorie: "Équipe, amis et voix"
sens: "Serveur → joueur"
numero: 184
---
# VoiceChatDataMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Équipe, amis et voix]]

Transporte la voix d'un joueur.

- Sens : **Serveur → joueur**
- Numéro : 184
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142790BB0`
- Vtable IDA : `0x14640A4F8`
- Lit et écrit ses données : `sub_142779C20`
- Cheat Engine : `Project76Profile.exe+2790BB0`

## Données transportées

- `SendReliable`
- `SourceEntityId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]], `DataMessageMixin`
