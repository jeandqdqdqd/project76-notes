---
type: "message"
role: "Prévient que le joueur a changé d'équipe"
categorie: "Équipe, amis et voix"
sens: "Joueur → serveur"
numero: 346
---
# PlayerLobbyMembershipChangedMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Équipe, amis et voix]]

Prévient que le joueur a changé d'équipe.

- Sens : **Joueur → serveur**
- Numéro : 346
- Envoyé par : [[sub_141D03A30]]<br>[[sub_141D03F00]]<br>[[sub_141D040D0]]
- Envoi appelé par : `sub_1420DC720`<br>`sub_14255D6D0`<br>`sub_14255F750`<br>`sub_1425628F0`<br>… (9 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146241028`
- Lit et écrit ses données : `sub_142791400`
- Cheat Engine : `Project76Profile.exe+1D03A30`

## Données transportées

- `LobbyId`
- `LobbyLeaderId`
- `PlayerTeamChangeReason`
- `PlayerTeamType`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
