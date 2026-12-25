---
type: "classe"
role: "distant + serveur + personnage + mouvement + composant"
parent: "ActorMotionComponent"
categorie: "Réseau et serveur"
vtable: "0x1463B8868"
serveur: "Oui"
---
# RemoteServerActorMotionComponent

Système : [[Réseau et serveur]] · Catégorie : [[Classes - Réseau et serveur]]

distant + serveur + personnage + mouvement + composant

- Vtable IDA : `0x1463B8868`
- Vtable Cheat Engine : `Project76Profile.exe+63B8868`
- Fonctions dans la vtable : environ 20
- Sûreté de l’explication : Mot à mot

> [!warning] Serveur : Oui
> Le serveur décide peut-être de ce point. Le changer dans le jeu local peut ne rien faire.

## Famille

- Parent : [[ActorMotionComponent]]
- Tous les parents : [[ActorMotionComponent]], [[InterpolatorComponent]], [[ObjectREFRNetworkEntityComponent]], [[NetworkComponent]], [[net.Component|net::Component]], `enable_shared_from_this<NetworkComponent>`, `BSCountedInstance<NetworkComponent>`, `BSTEventSink<ActorChangedEvent>`, [[BSTEventDetail.SinkBase|BSTEventDetail::SinkBase]]
