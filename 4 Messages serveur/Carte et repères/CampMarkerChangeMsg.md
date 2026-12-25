---
type: "message"
role: "Met à jour le repère d'un CAMP"
categorie: "Carte et repères"
sens: "Serveur → joueur"
numero: 88
---
# CampMarkerChangeMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Carte et repères]]

Met à jour le repère d'un CAMP.

- Sens : **Serveur → joueur**
- Numéro : 88
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427AA700`
- Vtable IDA : `0x1463FF240`
- Lit et écrit ses données : `sub_14276DF40`
- Cheat Engine : `Project76Profile.exe+27AA700`

## Données transportées

- `std::underlying_type<MARKER_TYPE>::type`
- `MarkerRefID`
- `MarkerOwnerRefID`
- `MarkerPositionX`
- `MarkerPositionY`
- `MarkerPositionZ`
- `SlotID`
- `IsActiveCamp`
- `IsPublic`
- `CustomName`
- `CustomIcon`
- `IsTeammateCamp`
- `IsVending`
- `BuiltBudgetPercent`
- `StoredBudgetPercent`
- `ShouldRemoveMarker`
- `IsVisitingShelter`
- `HasShelterEntrances`
- `HasPlacedItems`
- `SubIconIDs`
- `ItemCategoryCounts`
- `arArray[i]`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
