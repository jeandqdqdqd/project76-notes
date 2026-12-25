---
type: "message"
role: "Demande le calcul d'un trajet court"
categorie: "Carte et repères"
sens: "Joueur → serveur"
numero: 390
aliases: ["NetworkPathManagerHelpers::RequestShortPathBuild"]
---
# NetworkPathManagerHelpers::RequestShortPathBuild

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Carte et repères]]

Demande le calcul d'un trajet court.

- Sens : **Joueur → serveur**
- Numéro : 390
- Envoyé par : Non trouvée
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1461E40D8`
- Lit et écrit ses données : `sub_141B0A6E0`
- Cheat Engine : `Project76Profile.exe+1B0A6E0`

## Données transportées

- `GoalLocation.x`
- `GoalLocation.y`
- `GoalLocation.z`
- `GoalCellID`
- `GoalWorldspaceID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
