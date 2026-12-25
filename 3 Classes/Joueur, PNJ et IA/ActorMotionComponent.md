---
type: "classe"
role: "Une partie des données d'un objet, partagée ou mise à jour par le réseau"
parent: "InterpolatorComponent"
categorie: "Joueur, PNJ et IA"
vtable: "0x1463A30B8"
---
# ActorMotionComponent

Système : [[PNJ et IA]] · Catégorie : [[Classes - Joueur, PNJ et IA]]

Une partie des données d'un objet, partagée ou mise à jour par le réseau.

- Vtable IDA : `0x1463A30B8`
- Vtable Cheat Engine : `Project76Profile.exe+63A30B8`
- Fonctions dans la vtable : environ 20
- Sûreté de l’explication : D'après le nom

## Famille

- Parent : [[InterpolatorComponent]]
- Tous les parents : [[InterpolatorComponent]], [[ObjectREFRNetworkEntityComponent]], [[NetworkComponent]], [[net.Component|net::Component]], `enable_shared_from_this<NetworkComponent>`, `BSCountedInstance<NetworkComponent>`, `BSTEventSink<ActorChangedEvent>`, [[BSTEventDetail.SinkBase|BSTEventDetail::SinkBase]]
- Enfants (2) : [[ClientAuthPlayerMotionComponent]], [[RemoteServerActorMotionComponent]]
