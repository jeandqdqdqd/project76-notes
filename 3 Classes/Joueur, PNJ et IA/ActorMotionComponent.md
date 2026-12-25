---
type: "classe"
role: "personnage + mouvement + composant"
parent: "InterpolatorComponent"
categorie: "Joueur, PNJ et IA"
vtable: "0x1463A30B8"
---
# ActorMotionComponent

Système : [[PNJ et IA]] · Catégorie : [[Classes - Joueur, PNJ et IA]]

personnage + mouvement + composant

- Vtable IDA : `0x1463A30B8`
- Vtable Cheat Engine : `Project76Profile.exe+63A30B8`
- Fonctions dans la vtable : environ 20
- Sûreté de l’explication : Mot à mot

## Famille

- Parent : [[InterpolatorComponent]]
- Tous les parents : [[InterpolatorComponent]], [[ObjectREFRNetworkEntityComponent]], [[NetworkComponent]], [[net.Component|net::Component]], `enable_shared_from_this<NetworkComponent>`, `BSCountedInstance<NetworkComponent>`, `BSTEventSink<ActorChangedEvent>`, [[BSTEventDetail.SinkBase|BSTEventDetail::SinkBase]]
- Enfants (2) : [[ClientAuthPlayerMotionComponent]], [[RemoteServerActorMotionComponent]]
