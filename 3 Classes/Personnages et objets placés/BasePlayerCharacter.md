---
type: "classe"
role: "Base des joueurs présents dans le monde"
parent: "Actor"
categorie: "Personnages et objets placés"
vtable: "0x1461B1E18"
---
# BasePlayerCharacter

Système : [[PNJ et IA]] · Catégorie : [[Classes - Personnages et objets placés]]

Base des joueurs présents dans le monde

- Vtable IDA : `0x1461B1E18`
- Vtable Cheat Engine : `Project76Profile.exe+61B1E18`
- Fonctions dans la vtable : environ 458
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[Actor]]
- Tous les parents : [[Actor]], [[TESObjectREFR]], [[TESForm]], [[BaseFormComponent]], [[BSHandleRefObject]], [[NiRefObject]], [[IAnimationGraphManagerHolder]], [[IKeywordFormBase]], [[ActorValueOwner]], `BSCountedInstance<TESObjectREFR>`, [[MagicTarget]], [[ActorState]], [[IMovementState]], [[IMovementInterface]], `BSTEventSource<ActorStateChangedEvent>`, [[BSTEventDetail.SourceBase|BSTEventDetail::SourceBase]], `BSCountedInstance<Actor>`, `BSTEventSink<BSMovementDataChangedEvent>`, [[BSTEventDetail.SinkBase|BSTEventDetail::SinkBase]], `BSTEventSink<BSTransformDeltaEvent>`, `BSTEventSink<BSSubGraphActivationUpdate>`, `BSTEventSink<bhkCharacterMoveFinishEvent>`, `BSTEventSink<bhkNonSupportContactEvent>`, `BSTEventSink<bhkCharacterStateChangeEvent>`, [[IPostAnimationChannelUpdateFunctor]], `BSTEventSource<MovementMessageUpdateRequestImmediate>`, `BSTEventSource<ActorCPMEvent>`, `BSTEventSource<ActorChangedEvent>`, `BSTEventSource<PathUpdateEvent>`, `BSTEventSource<PathSetEvent>`, `BSTEventSource<ActorMeleeAttackEvent>`
- Enfants (2) : [[LocalPlayerCharacter]], [[RemotePlayerCharacter]]
