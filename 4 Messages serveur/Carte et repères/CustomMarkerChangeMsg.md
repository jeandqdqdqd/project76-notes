---
type: "message"
role: "Met à jour un repère personnalisé"
categorie: "Carte et repères"
sens: "Serveur → joueur"
numero: 251
---
# CustomMarkerChangeMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Carte et repères]]

Met à jour un repère personnalisé.

- Sens : **Serveur → joueur**
- Numéro : 251
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AA830`
- Vtable IDA : `0x146400200`
- Lit et écrit ses données : `sub_14276EFF0`
- Cheat Engine : `Project76Profile.exe+27AA830`

## Données transportées

- `MARKER_TYPE`
- `MarkerRefID`
- `MarkerOwnerRefID`
- `WorldTrackingRefID`
- `LocalTrackingRefID`
- `MarkerPositionX`
- `MarkerPositionY`
- `MarkerPositionZ`
- `bRemoveMarker`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
