---
type: "message"
role: "Explique pourquoi une quête n'a pas démarré"
categorie: "Quêtes, défis et saisons"
sens: "Serveur → joueur"
numero: 185
---
# FailedToStartQuest

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Quêtes, défis et saisons]]

Explique pourquoi une quête n'a pas démarré.

- Sens : **Serveur → joueur**
- Numéro : 185
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : [[sub_1427936F0]]
- Vtable IDA : `0x146451E90`
- Lit et écrit ses données : `sub_1427931E0`
- Cheat Engine : `Project76Profile.exe+27936F0`

## Données transportées

- `m_playerTarget`
- `m_questId`
- `m_keywordId`
- `m_aliasFailId`
- `m_aliasRejectEntityId`
- `m_failedDueFillAliasMatchId`
- `AliasFailReasonType`
- `m_failedDueToTimeOut`
- `QuestFailedToCreateReason`
- `m_visited`
- `m_StoppedNodeId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
