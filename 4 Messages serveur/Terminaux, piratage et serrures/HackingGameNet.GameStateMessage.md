---
type: "message"
role: "Donne les mots et le nombre d'essais du piratage"
categorie: "Terminaux, piratage et serrures"
sens: "Serveur → joueur"
numero: 304
aliases: ["HackingGameNet::GameStateMessage"]
---
# HackingGameNet::GameStateMessage

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Terminaux, piratage et serrures]]

Donne les mots et le nombre d'essais du piratage.

- Sens : **Serveur → joueur**
- Numéro : 304
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B9840`
- Vtable IDA : `0x14640FBB8`
- Lit et écrit ses données : `sub_1427B96E0`
- Cheat Engine : `Project76Profile.exe+27B9840`

## Données transportées

- `Guesses`
- `GameWords`
- `GeneratedGarbageChars`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
