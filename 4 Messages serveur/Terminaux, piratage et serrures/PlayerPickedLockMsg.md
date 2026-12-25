---
type: "message"
role: "Prévient que la serrure est crochetée"
categorie: "Terminaux, piratage et serrures"
sens: "Joueur → serveur"
numero: 97
---
# PlayerPickedLockMsg

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Terminaux, piratage et serrures]]

Prévient que la serrure est crochetée.

- Sens : **Joueur → serveur**
- Numéro : 97
- Envoyé par : [[sub_1418895A0]]<br>[[sub_142692DD0]]<br>[[sub_142EC9FC0]]
- Envoi appelé par : `sub_141106290`<br>`sub_1411195E0`<br>[[sub_14111D2A0]]<br>`sub_1413D1DE0`<br>… (5 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1461B3718`
- Lit et écrit ses données : `sub_1418AC8E0`
- Cheat Engine : `Project76Profile.exe+18895A0`

## Données transportées

- `m_LockTargetEntityID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
