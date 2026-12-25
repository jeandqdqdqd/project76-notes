---
type: "message"
role: "Indique si un joueur a un micro"
categorie: "Équipe, amis et voix"
sens: "Serveur → joueur"
numero: 89
---
# VoiceChatStatusMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Équipe, amis et voix]]

Indique si un joueur a un micro.

- Sens : **Serveur → joueur**
- Numéro : 89
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142790B80`
- Vtable IDA : `0x14640A288`
- Lit et écrit ses données : `sub_142779DB0`
- Cheat Engine : `Project76Profile.exe+2790B80`

## Données transportées

- `bHasMic`
- `SourceEntityId`
- `TargetEntityId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
