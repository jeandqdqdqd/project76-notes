---
type: "classe"
role: "Représente une cible de combat qui n'est pas un personnage"
parent: "Actor"
categorie: "Personnages et objets placés"
vtable: "0x1461DCAC0"
---
# CombatTargetProxy

Système : [[PNJ et IA]] · Catégorie : [[Classes - Personnages et objets placés]]

Représente une cible de combat qui n'est pas un personnage.

- Vtable IDA : `0x1461DCAC0`
- Vtable Cheat Engine : `Project76Profile.exe+61DCAC0`
- Fonctions dans la vtable : environ 415
- Sûreté de l’explication : D'après le nom

## Famille

- Parent : [[Actor]]
- Tous les parents : [[Actor]], [[TESObjectREFR]], [[TESForm]], [[BaseFormComponent]], [[BSHandleRefObject]], [[NiRefObject]], [[IAnimationGraphManagerHolder]], [[IKeywordFormBase]], [[ActorValueOwner]], `BSCountedInstance<TESObjectREFR>`, [[MagicTarget]], [[ActorState]], [[IMovementState]], [[IMovementInterface]], `BSTEventSource<ActorStateChangedEvent>`, [[BSTEventDetail.SourceBase|BSTEventDetail::SourceBase]], `BSCountedInstance<Actor>`, `BSTEventSink<BSMovementDataChangedEvent>`, [[BSTEventDetail.SinkBase|BSTEventDetail::SinkBase]], `BSTEventSink<BSTransformDeltaEvent>`, `BSTEventSink<BSSubGraphActivationUpdate>`, `BSTEventSink<bhkCharacterMoveFinishEvent>`, `BSTEventSink<bhkNonSupportContactEvent>`, `BSTEventSink<bhkCharacterStateChangeEvent>`, [[IPostAnimationChannelUpdateFunctor]], `BSTEventSource<MovementMessageUpdateRequestImmediate>`, `BSTEventSource<ActorCPMEvent>`, `BSTEventSource<ActorChangedEvent>`, `BSTEventSource<PathUpdateEvent>`, `BSTEventSource<PathSetEvent>`, `BSTEventSource<ActorMeleeAttackEvent> >`
- Enfants (1) : [[CombatTargetObjectProxy]]
