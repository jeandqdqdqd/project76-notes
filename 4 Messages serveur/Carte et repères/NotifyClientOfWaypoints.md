---
type: "message"
role: "Donne les points d'un trajet"
categorie: "Carte et repères"
sens: "Serveur → joueur"
numero: 123
---
# NotifyClientOfWaypoints

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Carte et repères]]

Donne les points d'un trajet.

- Sens : **Serveur → joueur**
- Numéro : 123
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278E200`
- Vtable IDA : `0x146408728`
- Lit et écrit ses données : `sub_14278DF00`
- Cheat Engine : `Project76Profile.exe+278E200`

## Données transportées

- `WaypointCount`
- `LocationsA[ui].x`
- `LocationsA[ui].y`
- `LocationsA[ui].z`
- `PathTarget`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
