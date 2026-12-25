---
type: "message"
role: "Fait dire une réplique à un personnage"
categorie: "Dialogues et holobandes"
sens: "Serveur → joueur"
numero: 265
aliases: ["DialogueNetworkRM::SayTopicInfoMessage"]
---
# DialogueNetworkRM::SayTopicInfoMessage

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Fait dire une réplique à un personnage.

- Sens : **Serveur → joueur**
- Numéro : 265
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_140AA16B0`
- Vtable IDA : `0x146411808`
- Lit et écrit ses données : `sub_142777250`
- Cheat Engine : `Project76Profile.exe+AA16B0`

## Données transportées

- `TopicInfoFormID`
- `ResponseIndex`
- `SpeakerEntityID`
- `TargetEntityID`
- `VoiceOverrideEntityID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
