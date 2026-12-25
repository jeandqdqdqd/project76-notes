---
type: "message"
role: "Prévient d'un changement d'état du joueur"
categorie: "Personnage et apparence"
sens: "Joueur → serveur"
numero: 6
---
# PlayerStatusMsg

Système : [[Joueur]] · Catégorie : [[Messages serveur - Personnage et apparence]]

Prévient d'un changement d'état du joueur.

- Sens : **Joueur → serveur**
- Numéro : 6
- Envoyé par : [[sub_14188F200]]<br>[[sub_14188F270]]
- Envoi appelé par : [[sub_1420BB090]]<br>[[sub_1420BD410]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1461B39D8`
- Lit et écrit ses données : `sub_1418AC9B0`
- Cheat Engine : `Project76Profile.exe+188F200`

## Données transportées

- `PlayerStatusMsg::Kind`
- `bEnable`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
