---
type: "message"
role: "Envoie le code tapé sur un clavier"
categorie: "Terminaux, piratage et serrures"
sens: "Joueur → serveur"
numero: 227
---
# PlayerEnteredKeycodeMsg

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Terminaux, piratage et serrures]]

Envoie le code tapé sur un clavier.

- Sens : **Joueur → serveur**
- Numéro : 227
- Envoyé par : [[sub_14234F650]]
- Envoi appelé par : `sub_14234F5F0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146336A38`
- Lit et écrit ses données : `sub_142352020`
- Cheat Engine : `Project76Profile.exe+234F650`

## Données transportées

- `KeypadID`
- `EnteredCode`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
