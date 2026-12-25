---
type: "message"
role: "Demande à lancer un choix du terminal"
categorie: "Terminaux, piratage et serrures"
sens: "Joueur → serveur"
numero: 282
aliases: ["TerminalNet::RequestServerResultsAction"]
---
# TerminalNet::RequestServerResultsAction

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Terminaux, piratage et serrures]]

Demande à lancer un choix du terminal.

- Sens : **Joueur → serveur**
- Numéro : 282
- Envoyé par : [[sub_1427B9CF0]]
- Envoi appelé par : `sub_142403890`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146410138`
- Lit et écrit ses données : `sub_1427BA120`
- Cheat Engine : `Project76Profile.exe+27B9CF0`

## Données transportées

- `MenuItemID`
- `QuestInstanceID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
