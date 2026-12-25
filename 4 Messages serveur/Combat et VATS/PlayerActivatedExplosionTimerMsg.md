---
type: "message"
role: "Prévient que le joueur a déclenché un explosif à retardement"
categorie: "Combat et VATS"
sens: "Joueur → serveur"
numero: 42
---
# PlayerActivatedExplosionTimerMsg

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Combat et VATS]]

Prévient que le joueur a déclenché un explosif à retardement.

- Sens : **Joueur → serveur**
- Numéro : 42
- Envoyé par : [[sub_142B81340]]<br>(prépare le message, envoi non suivi)
- Envoi appelé par : `sub_142B43C20`<br>[[sub_142B45A40]]<br>`sub_142B57B60`<br>[[sub_142B599D0]]<br>… (5 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640A7B0`
- Lit et écrit ses données : `sub_142772400`
- Cheat Engine : `Project76Profile.exe+2772400`

## Données transportées

Aucune donnée nommée

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
