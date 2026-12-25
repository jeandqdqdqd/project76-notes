---
type: "classe"
role: "Un personnage présent dans le monde (PNJ, créature ou joueur)"
parent: "TESObjectREFR"
structure: "Oui"
categorie: "Personnages et objets placés"
vtable: "0x1464A59B0"
---
# Actor

Système : [[PNJ et IA]] · Catégorie : [[Classes - Personnages et objets placés]]

Un personnage présent dans le monde (PNJ, créature ou joueur)

- Vtable IDA : `0x1464A59B0`
- Vtable Cheat Engine : `Project76Profile.exe+64A59B0`
- Fonctions dans la vtable : environ 409
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESObjectREFR]]
- Tous les parents : [[TESObjectREFR]], [[TESForm]], [[BaseFormComponent]], [[BSHandleRefObject]], [[NiRefObject]], [[IAnimationGraphManagerHolder]], [[IKeywordFormBase]], [[ActorValueOwner]], `BSCountedInstance<TESObjectREFR>`, [[MagicTarget]], [[ActorState]], [[IMovementState]], [[IMovementInterface]], `BSTEventSource<ActorStateChangedEvent>`, [[BSTEventDetail.SourceBase|BSTEventDetail::SourceBase]], `BSCountedInstance<Actor>`, `BSTEventSink<BSMovementDataChangedEvent>`, [[BSTEventDetail.SinkBase|BSTEventDetail::SinkBase]], `BSTEventSink<BSTransformDeltaEvent>`, `BSTEventSink<BSSubGraphActivationUpdate>`, `BSTEventSink<bhkCharacterMoveFinishEvent>`, `BSTEventSink<bhkNonSupportContactEvent>`, `BSTEventSink<bhkCharacterStateChangeEvent>`, [[IPostAnimationChannelUpdateFunctor]], `BSTEventSource<MovementMessageUpdateRequestImmediate>`, `BSTEventSource<ActorCPMEvent>`, `BSTEventSource<ActorChangedEvent>`, `BSTEventSource<PathUpdateEvent>`, `BSTEventSource<PathSetEvent>`, `BSTEventSource<ActorMeleeAttackEvent>`
- Enfants (2) : [[BasePlayerCharacter]], [[CombatTargetProxy]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x28` | Classe | BSHandleRefObject | Partie héritée : BSHandleRefObject commence ici | Sûr |
| `+0x40` | Classe | IAnimationGraphManagerHolder | Partie héritée : IAnimationGraphManagerHolder commence ici | Sûr |
| `+0x50` | Classe | ActorValueOwner | Partie héritée : ActorValueOwner commence ici | Sûr |
| `+0x100` | Classe | MagicTarget | Partie héritée : MagicTarget commence ici | Sûr |
| `+0x160` | Classe | ActorState | Partie héritée : ActorState commence ici | Sûr |
| `+0x1C8` | Bits | État de vie | Bits 17 à 20 : 1 ou 2 = mort | Sûr |
| `+0x2C8` | Classe | IPostAnimationChannelUpdateFunctor | Partie héritée : IPostAnimationChannelUpdateFunctor commence ici | Sûr |
| `+0x8FC` | Bits | Prêt à avoir un corps | Bit 0x800 | Supposé |
