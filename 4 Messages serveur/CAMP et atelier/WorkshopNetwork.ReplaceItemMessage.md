---
type: "message"
role: "Demande à remplacer un objet construit"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 86
aliases: ["WorkshopNetwork::ReplaceItemMessage"]
---
# WorkshopNetwork::ReplaceItemMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à remplacer un objet construit.

- Sens : **Joueur → serveur**
- Numéro : 86
- Envoyé par : [[sub_140F1A930]]
- Envoi appelé par : `sub_140F23B30`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A410`
- Lit et écrit ses données : `sub_1427BD870`
- Cheat Engine : `Project76Profile.exe+F1A930`

## Données transportées

- `WorkshopID`
- `ReplacementFormID`
- `NewBaseObjectID`
- `ItemID`
- `bSwapForFree`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
