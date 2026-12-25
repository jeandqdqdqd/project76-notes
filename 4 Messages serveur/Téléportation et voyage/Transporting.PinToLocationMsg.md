---
type: "message"
role: "Bloque le joueur à une position"
categorie: "Téléportation et voyage"
sens: "Serveur → joueur"
numero: 221
aliases: ["Transporting::PinToLocationMsg"]
---
# Transporting::PinToLocationMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Bloque le joueur à une position.

- Sens : **Serveur → joueur**
- Numéro : 221
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427E8E70`
- Vtable IDA : `0x146410838`
- Lit et écrit ses données : `sub_1427E8C10`
- Cheat Engine : `Project76Profile.exe+27E8E70`

## Données transportées

- `Position.x`
- `Position.y`
- `Position.z`
- `Heading`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
