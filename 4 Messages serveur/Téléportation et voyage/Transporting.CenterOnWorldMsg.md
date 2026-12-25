---
type: "message"
role: "Déplace le joueur vers un monde et une case de la carte"
categorie: "Téléportation et voyage"
sens: "Les deux sens"
numero: 121
aliases: ["Transporting::CenterOnWorldMsg"]
---
# Transporting::CenterOnWorldMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Déplace le joueur vers un monde et une case de la carte.

- Sens : **Les deux sens**
- Numéro : 121
- Envoyé par : [[sub_142A2D9F0]]<br>[[sub_142A2DB60]]
- Envoi appelé par : `sub_140AEE220`<br>`sub_140CA5E70`<br>`sub_142843A80`<br>`sub_142889F20`
- Reçu par : `sub_1427E8B10`
- Vtable IDA : `0x1464107B8`
- Lit et écrit ses données : `sub_1427E8970`
- Cheat Engine : `Project76Profile.exe+2A2D9F0`
- Nom trouvé dans le code : `LocalPlayerCharacter::CenterOnCell`, `LocalPlayerCharacter::CenterOnWorld`

## Données transportées

- `WorldSpaceEditorID`
- `CellX`
- `CellY`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
