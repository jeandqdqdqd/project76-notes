---
type: "message"
role: "Commence un dialogue et donne les choix de réponse"
categorie: "Dialogues et holobandes"
sens: "Serveur → joueur"
numero: 101
aliases: ["DialogueNetworkRM::StartPlayerDialogueActionMessage"]
---
# DialogueNetworkRM::StartPlayerDialogueActionMessage

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Commence un dialogue et donne les choix de réponse.

- Sens : **Serveur → joueur**
- Numéro : 101
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : [[sub_140AA20F0]]
- Vtable IDA : `0x146412548`
- Lit et écrit ses données : `sub_142778520`
- Cheat Engine : `Project76Profile.exe+AA20F0`

## Données transportées

- `SpeakerFormID`
- `QuestInstanceID`
- `PlayerSceneActionTopicInfoIDs`
- `AlwaysShowPlayerSceneActionTopicInfoIDs`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
