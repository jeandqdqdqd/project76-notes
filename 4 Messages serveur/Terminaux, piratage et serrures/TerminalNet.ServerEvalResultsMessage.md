---
type: "message"
role: "Donne le contenu d'un menu de terminal"
categorie: "Terminaux, piratage et serrures"
sens: "Serveur → joueur"
numero: 253
aliases: ["TerminalNet::ServerEvalResultsMessage"]
---
# TerminalNet::ServerEvalResultsMessage

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Terminaux, piratage et serrures]]

Donne le contenu d'un menu de terminal.

- Sens : **Serveur → joueur**
- Numéro : 253
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427BA530`
- Vtable IDA : `0x1464101B8`
- Lit et écrit ses données : `sub_1427BA260`
- Cheat Engine : `Project76Profile.exe+27BA530`

## Données transportées

- `TerminalRefId`
- `HasExtraMenuItems`
- `ExtraTextDataSequenceNumber`
- `PackedResults`
- `arrayElement`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
