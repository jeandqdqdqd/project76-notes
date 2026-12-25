---
type: "catégorie"
elements: 14
---
# Messages serveur - Carte et repères

Système : [[Déplacements et téléportation]]

14 éléments.

- [[CustomMarkerChangeMsg]] : Met à jour un repère personnalisé (Serveur → joueur)
- [[TravelMarkerChangeMsg]] : Met à jour un repère de voyage (Serveur → joueur)
- [[CampMarkerChangeMsg]] : Met à jour le repère d'un CAMP (Serveur → joueur)
- [[ClosestMapMarkerMsg]] : Donne le repère le plus proche (Serveur → joueur)
- [[DiscoveredRegionMsg]] : Prévient qu'une région est découverte (Serveur → joueur)
- [[RequestPlaceMapWaypointOnServerMsg]] : Demande à poser une destination sur la carte (Joueur → serveur)
- [[PlaceMapWaypointResultMsg]] : Dit si la destination a été posée (Serveur → joueur)
- [[NotifyClientOfWaypoints]] : Donne les points d'un trajet (Serveur → joueur)
- [[BuildPathForGuideEffect]] : Demande un trajet pour l'effet de guidage (Joueur → serveur)
- [[NetworkPathManagerHelpers.RequestShortPathBuild|NetworkPathManagerHelpers::RequestShortPathBuild]] : Demande le calcul d'un trajet court (Joueur → serveur)
- [[ShowTargetingMapRequestMsg]] : Ouvre la carte de ciblage (Serveur → joueur)
- [[OnTargetingMapDoneMsg]] : Envoie le point choisi sur la carte de ciblage (Joueur → serveur)
- [[NukeLaunchResultMsg]] : Dit si le tir nucléaire a réussi (Serveur → joueur)
- [[NukeEMPStartMessage]] : Déclenche l'effet électromagnétique d'une bombe nucléaire (Serveur → joueur)
