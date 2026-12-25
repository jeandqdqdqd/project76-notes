---
type: "message"
role: "Prévient que le joueur commence à crocheter une serrure"
categorie: "Terminaux, piratage et serrures"
sens: "Joueur → serveur"
numero: 207
---
# PlayerStartPickingLockMsg

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Terminaux, piratage et serrures]]

Prévient que le joueur commence à crocheter une serrure.

- Sens : **Joueur → serveur**
- Numéro : 207
- Envoyé par : [[sub_142EC8B90]]
- Envoi appelé par : [[sub_1418895A0]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1463FE3F0`
- Lit et écrit ses données : `sub_142772CE0`
- Cheat Engine : `Project76Profile.exe+2EC8B90`

## Données transportées

- `m_LockTargetEntityID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
