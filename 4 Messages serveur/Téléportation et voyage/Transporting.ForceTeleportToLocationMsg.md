---
type: "message"
role: "Téléporte le joueur à une position"
categorie: "Téléportation et voyage"
sens: "Serveur → joueur"
numero: 281
aliases: ["Transporting::ForceTeleportToLocationMsg"]
---
# Transporting::ForceTeleportToLocationMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Téléporte le joueur à une position.

- Sens : **Serveur → joueur**
- Numéro : 281
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427E7990`
- Vtable IDA : `0x1464104B8`
- Lit et écrit ses données : `sub_1427E76C0`
- Cheat Engine : `Project76Profile.exe+27E7990`

## Données transportées

- `Location.x`
- `Location.y`
- `Location.z`
- `LocationID`
- `Heading`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
