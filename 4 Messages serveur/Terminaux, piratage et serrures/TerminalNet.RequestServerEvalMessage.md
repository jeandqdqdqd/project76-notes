---
type: "message"
role: "Demande le contenu d'un menu de terminal"
categorie: "Terminaux, piratage et serrures"
sens: "Joueur → serveur"
numero: 320
aliases: ["TerminalNet::RequestServerEvalMessage"]
---
# TerminalNet::RequestServerEvalMessage

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Terminaux, piratage et serrures]]

Demande le contenu d'un menu de terminal.

- Sens : **Joueur → serveur**
- Numéro : 320
- Envoyé par : [[sub_1427B9CA0]]
- Envoi appelé par : `sub_1424025C0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640FF38`
- Lit et écrit ses données : `sub_1427B9E90`
- Cheat Engine : `Project76Profile.exe+27B9CA0`

## Données transportées

- `QuestInstanceID`
- `bTopLevel`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
