---
type: "message"
role: "Envoie une action de duel, comme une revanche"
categorie: "Mort, réanimation et duels"
sens: "Joueur → serveur"
numero: 388
---
# ActiveDuelServerMsg

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Mort, réanimation et duels]]

Envoie une action de duel, comme une revanche.

- Sens : **Joueur → serveur**
- Numéro : 388
- Envoyé par : Non trouvée
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14639D5E0`
- Lit et écrit ses données : `sub_1425E3380`
- Cheat Engine : `Project76Profile.exe+25E3380`

## Données transportées

- `DuelMessageType`
- `Data.Revenge.RevengerId`
- `Data.Revenge.TargetId`

## Famille

- Parent : [[ActiveDuelMessage]]
- Tous les parents : [[ActiveDuelMessage]], [[BaseGameNetworkMessage]]
