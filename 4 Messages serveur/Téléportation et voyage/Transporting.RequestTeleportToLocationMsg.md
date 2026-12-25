---
type: "message"
role: "Demande à être téléporté à une position"
categorie: "Téléportation et voyage"
sens: "Joueur → serveur"
numero: 271
aliases: ["Transporting::RequestTeleportToLocationMsg"]
---
# Transporting::RequestTeleportToLocationMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Demande à être téléporté à une position.

- Sens : **Joueur → serveur**
- Numéro : 271
- Envoyé par : [[sub_142A53840]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464108B8`
- Lit et écrit ses données : `sub_1427E8F30`
- Cheat Engine : `Project76Profile.exe+2A53840`
- Nom trouvé dans le code : `Transporting::Client`

## Données transportées

- `Location.x`
- `Location.y`
- `Location.z`
- `Rotation.z`
- `Rotation.x`
- `bAllowWorldSpace`
- `InstanceEntranceOption`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
