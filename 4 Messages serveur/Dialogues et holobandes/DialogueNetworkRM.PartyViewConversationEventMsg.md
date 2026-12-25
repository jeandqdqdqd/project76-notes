---
type: "message"
role: "Montre à l'équipe une réplique du dialogue"
categorie: "Dialogues et holobandes"
sens: "Serveur → joueur"
numero: 41
aliases: ["DialogueNetworkRM::PartyViewConversationEventMsg"]
---
# DialogueNetworkRM::PartyViewConversationEventMsg

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Montre à l'équipe une réplique du dialogue.

- Sens : **Serveur → joueur**
- Numéro : 41
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_140AA1C00`
- Vtable IDA : `0x146411BF0`
- Lit et écrit ses données : `sub_142771880`
- Cheat Engine : `Project76Profile.exe+AA1C00`

## Données transportées

- `SpeakerID`
- `TopicInfoID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
