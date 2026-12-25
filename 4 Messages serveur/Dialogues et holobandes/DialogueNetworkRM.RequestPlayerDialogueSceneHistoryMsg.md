---
type: "message"
role: "Demande l'historique du dialogue d'un joueur"
categorie: "Dialogues et holobandes"
sens: "Joueur → serveur"
numero: 206
aliases: ["DialogueNetworkRM::RequestPlayerDialogueSceneHistoryMsg"]
---
# DialogueNetworkRM::RequestPlayerDialogueSceneHistoryMsg

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Demande l'historique du dialogue d'un joueur.

- Sens : **Joueur → serveur**
- Numéro : 206
- Envoyé par : [[sub_140AA15A0]]
- Envoi appelé par : [[sub_1424C0670]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145E4E090`
- Lit et écrit ses données : `sub_140AA4A70`
- Cheat Engine : `Project76Profile.exe+AA15A0`

## Données transportées

- `PlayerToGetHistoryFrom`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
