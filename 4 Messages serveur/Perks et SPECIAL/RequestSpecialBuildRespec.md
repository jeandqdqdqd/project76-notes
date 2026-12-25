---
type: "message"
role: "Demande à redistribuer les points d'une configuration"
categorie: "Perks et SPECIAL"
sens: "Joueur → serveur"
numero: 218
---
# RequestSpecialBuildRespec

Système : [[Perks, magie et effets]] · Catégorie : [[Messages serveur - Perks et SPECIAL]]

Demande à redistribuer les points d'une configuration.

- Sens : **Joueur → serveur**
- Numéro : 218
- Envoyé par : [[sub_141CE60A0]]
- Envoi appelé par : `sub_141F21920`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14623A280`
- Lit et écrit ses données : `sub_141CE96D0`
- Cheat Engine : `Project76Profile.exe+1CE60A0`

## Données transportées

- `BuildID`
- `PunchCardMachineID`
- `SpecialValues`
- `arArray[i]`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
