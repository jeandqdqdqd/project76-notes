---
type: "message"
role: "Accepte la réapparition et donne l'endroit"
categorie: "Mort, réanimation et duels"
sens: "Serveur → joueur"
numero: 394
aliases: ["Transporting::ApproveResurrectMsg"]
---
# Transporting::ApproveResurrectMsg

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Mort, réanimation et duels]]

Accepte la réapparition et donne l'endroit.

- Sens : **Serveur → joueur**
- Numéro : 394
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427E7110`
- Vtable IDA : `0x1464103B8`
- Lit et écrit ses données : `sub_1427E6E00`
- Cheat Engine : `Project76Profile.exe+27E7110`

## Données transportées

- `TargetPlayerID`
- `RespawnData.fX`
- `RespawnData.fY`
- `RespawnData.fZ`
- `RespawnData.fHeading`
- `RespawnData.locationID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
