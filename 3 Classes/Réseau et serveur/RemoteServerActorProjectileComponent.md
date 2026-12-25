---
type: "classe"
role: "distant + serveur + personnage + projectile + composant"
parent: "ActorProjectileSnapshotComponent"
categorie: "Réseau et serveur"
vtable: "0x1463BB840"
serveur: "Oui"
---
# RemoteServerActorProjectileComponent

Système : [[Réseau et serveur]] · Catégorie : [[Classes - Réseau et serveur]]

distant + serveur + personnage + projectile + composant

- Vtable IDA : `0x1463BB840`
- Vtable Cheat Engine : `Project76Profile.exe+63BB840`
- Fonctions dans la vtable : environ 19
- Sûreté de l’explication : Mot à mot

> [!warning] Serveur : Oui
> Le serveur décide peut-être de ce point. Le changer dans le jeu local peut ne rien faire.

## Famille

- Parent : [[ActorProjectileSnapshotComponent]]
- Tous les parents : [[ActorProjectileSnapshotComponent]], [[ObjectREFRNetworkEntityComponent]], [[NetworkComponent]], [[net.Component|net::Component]], `enable_shared_from_this<NetworkComponent>`, `BSCountedInstance<NetworkComponent>`, `BSTEventSink<ActorChangedEvent>`, [[BSTEventDetail.SinkBase|BSTEventDetail::SinkBase]]
