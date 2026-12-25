---
type: "message"
role: "Envoie le bonus choisi"
categorie: "Terminaux, piratage et serrures"
sens: "Joueur → serveur"
numero: 200
aliases: ["HackingGameNet::BonusGuessMessage"]
---
# HackingGameNet::BonusGuessMessage

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Terminaux, piratage et serrures]]

Envoie le bonus choisi.

- Sens : **Joueur → serveur**
- Numéro : 200
- Envoyé par : [[sub_1427B96A0]]
- Envoi appelé par : [[sub_141C94340]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640FCB8`
- Lit et écrit ses données : `sub_1427B9940`
- Cheat Engine : `Project76Profile.exe+27B96A0`

## Données transportées

- `BonusIndex`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
