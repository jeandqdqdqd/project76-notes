---
type: "classe"
role: "personnage + projectile + état envoyé au réseau + composant"
parent: "ObjectREFRNetworkEntityComponent"
categorie: "Réseau et serveur"
vtable: "0x1463A6D58"
---
# ActorProjectileSnapshotComponent

Système : [[Réseau et serveur]] · Catégorie : [[Classes - Réseau et serveur]]

personnage + projectile + état envoyé au réseau + composant

- Vtable IDA : `0x1463A6D58`
- Vtable Cheat Engine : `Project76Profile.exe+63A6D58`
- Fonctions dans la vtable : environ 19
- Sûreté de l’explication : Mot à mot

## Famille

- Parent : [[ObjectREFRNetworkEntityComponent]]
- Tous les parents : [[ObjectREFRNetworkEntityComponent]], [[NetworkComponent]], [[net.Component|net::Component]], `enable_shared_from_this<NetworkComponent>`, `BSCountedInstance<NetworkComponent>`, `BSTEventSink<ActorChangedEvent>`, [[BSTEventDetail.SinkBase|BSTEventDetail::SinkBase]]
- Enfants (2) : [[ClientAuthProjectileComponent]], [[RemoteServerActorProjectileComponent]]
