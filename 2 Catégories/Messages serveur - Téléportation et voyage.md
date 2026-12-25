---
type: "catégorie"
elements: 24
---
# Messages serveur - Téléportation et voyage

Système : [[Déplacements et téléportation]]

24 éléments.

- [[Transporting.RequestTeleportToLocationMsg|Transporting::RequestTeleportToLocationMsg]] : Demande à être téléporté à une position (Joueur → serveur)
- [[Transporting.DenyTeleportToLocationMsg|Transporting::DenyTeleportToLocationMsg]] : Refuse la téléportation et donne la raison (Serveur → joueur)
- [[Transporting.ForceTeleportToLocationMsg|Transporting::ForceTeleportToLocationMsg]] : Téléporte le joueur à une position (Serveur → joueur)
- [[Transporting.ForceTeleportToREFRMsg|Transporting::ForceTeleportToREFRMsg]] : Téléporte le joueur vers un objet du monde (Serveur → joueur)
- [[Transporting.ForceMoveToTransformMsg|Transporting::ForceMoveToTransformMsg]] : Déplace le joueur à une position et une direction précises (Serveur → joueur)
- [[Transporting.PinToLocationMsg|Transporting::PinToLocationMsg]] : Bloque le joueur à une position (Serveur → joueur)
- [[Transporting.ActivateClientTeleportDoorMsg|Transporting::ActivateClientTeleportDoorMsg]] : Fait passer le joueur par une porte de chargement (Serveur → joueur)
- [[Transporting.CenterOnCellMsg|Transporting::CenterOnCellMsg]] : Déplace le joueur vers une cellule (Les deux sens)
- [[Transporting.CenterOnWorldMsg|Transporting::CenterOnWorldMsg]] : Déplace le joueur vers un monde et une case de la carte (Les deux sens)
- [[Transporting.ClientStateMsg|Transporting::ClientStateMsg]] : Indique où en est le joueur dans son voyage (Joueur → serveur)
- [[Transporting.NotifyClientAreaLoadedMsg|Transporting::NotifyClientAreaLoadedMsg]] : Prévient que la zone est chargée (Serveur → joueur)
- [[Transporting.NotifyClientTransportPositionFinalizedMsg|Transporting::NotifyClientTransportPositionFinalizedMsg]] : Prévient que la position d'arrivée est définitive (Serveur → joueur)
- [[Transporting.PendingQuickplayTeleportMsg|Transporting::PendingQuickplayTeleportMsg]] : Prévient d'une téléportation en attente vers une partie rapide (Serveur → joueur)
- [[RequestReturnToPreviousLocation]] : Demande à revenir au lieu précédent (Joueur → serveur)
- [[FastTravel.RequestFastTravelToMapMarkerMsg|FastTravel::RequestFastTravelToMapMarkerMsg]] : Demande un voyage rapide vers un repère de la carte (Joueur → serveur)
- [[FastTravel.RequestCancelPendingFastTravelMsg|FastTravel::RequestCancelPendingFastTravelMsg]] : Demande à annuler le voyage rapide en attente (Joueur → serveur)
- [[FastTravel.DenyFastTravelToMapMarkerMsg|FastTravel::DenyFastTravelToMapMarkerMsg]] : Refuse le voyage rapide et donne la raison (Serveur → joueur)
- [[FastTravel.FastTravelStartedMsg|FastTravel::FastTravelStartedMsg]] : Prévient que le voyage rapide commence (Serveur → joueur)
- [[FastTravel.PendingFastTravelCanceledMsg|FastTravel::PendingFastTravelCanceledMsg]] : Prévient que le voyage rapide est annulé (Serveur → joueur)
- [[AbortTransportToInstancedCellMsg]] : Annule le voyage vers une zone privée (Serveur → joueur)
- [[CreateInstancedCellInLocationMsg]] : Crée une zone privée (instance) dans un lieu (Serveur → joueur)
- [[RequestActivateInstancedLoadDoorMsg]] : Demande à entrer par la porte d'une zone privée (Joueur → serveur)
- [[TeamLeaderLeftInstanceMsg]] : Prévient que le chef d'équipe a quitté la zone privée (Serveur → joueur)
- [[TeamLeaderLeftInstanceCancelMsg]] : Annule l'alerte de départ du chef d'équipe (Serveur → joueur)
