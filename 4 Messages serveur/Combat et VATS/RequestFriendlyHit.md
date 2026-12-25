---
type: "message"
role: "Signale une touche sur un allié"
categorie: "Combat et VATS"
sens: "Joueur → serveur"
numero: 161
---
# RequestFriendlyHit

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Combat et VATS]]

Signale une touche sur un allié.

- Sens : **Joueur → serveur**
- Numéro : 161
- Envoyé par : [[sub_14278A390]]<br>(prépare le message, envoi non suivi)
- Envoi appelé par : [[sub_14297BC40]]<br>`sub_14297D9D0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146404538`
- Lit et écrit ses données : `sub_14278A480`
- Cheat Engine : `Project76Profile.exe+278A480`

## Données transportées

- `WeaponServerID`
- `WeaponClientID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
