---
type: "message"
role: "Demande à passer une réplique"
categorie: "Dialogues et holobandes"
sens: "Joueur → serveur"
numero: 393
aliases: ["DialogueNetworkRM::PlayerRequestDialogueSkip"]
---
# DialogueNetworkRM::PlayerRequestDialogueSkip

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Demande à passer une réplique.

- Sens : **Joueur → serveur**
- Numéro : 393
- Envoyé par : [[sub_140AA1500]]
- Envoi appelé par : `sub_14251FFB0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145E4DF58`
- Lit et écrit ses données : `sub_140AA4990`
- Cheat Engine : `Project76Profile.exe+AA1500`

## Données transportées

- `ActorIDToRequestSkipFor`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
