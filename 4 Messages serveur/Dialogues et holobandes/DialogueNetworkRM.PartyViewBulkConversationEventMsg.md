---
type: "message"
role: "Montre à l'équipe tout l'historique du dialogue"
categorie: "Dialogues et holobandes"
sens: "Serveur → joueur"
numero: 326
aliases: ["DialogueNetworkRM::PartyViewBulkConversationEventMsg"]
---
# DialogueNetworkRM::PartyViewBulkConversationEventMsg

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Montre à l'équipe tout l'historique du dialogue.

- Sens : **Serveur → joueur**
- Numéro : 326
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_140AA1D60`
- Vtable IDA : `0x146411DB0`
- Lit et écrit ses données : `sub_1427714F0`
- Cheat Engine : `Project76Profile.exe+AA1D60`

## Données transportées

- `HistoryOwner`
- `historySize`
- `ConversationHistory[i].NPCResponseTopicInfoID`
- `ConversationHistory[i].SpeakerID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
