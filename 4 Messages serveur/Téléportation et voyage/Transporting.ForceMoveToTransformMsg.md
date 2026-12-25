---
type: "message"
role: "Déplace le joueur à une position et une direction précises"
categorie: "Téléportation et voyage"
sens: "Serveur → joueur"
numero: 248
aliases: ["Transporting::ForceMoveToTransformMsg"]
---
# Transporting::ForceMoveToTransformMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Déplace le joueur à une position et une direction précises.

- Sens : **Serveur → joueur**
- Numéro : 248
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : [[sub_1427E7EA0]]
- Vtable IDA : `0x146410538`
- Lit et écrit ses données : `sub_1427E7AA0`
- Cheat Engine : `Project76Profile.exe+27E7EA0`

## Données transportées

- `Position.x`
- `Position.y`
- `Position.z`
- `Heading`
- `Delay`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
