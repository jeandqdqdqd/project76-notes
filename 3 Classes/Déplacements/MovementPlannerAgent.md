---
type: "classe"
role: "mouvement + « planner » + « agent »"
parent: "MovementAgent"
categorie: "Déplacements"
vtable: "0x146C129F8"
---
# MovementPlannerAgent

Système : [[Déplacements et téléportation]] · Catégorie : [[Classes - Déplacements]]

mouvement + « planner » + « agent »

- Vtable IDA : `0x146C129F8`
- Vtable Cheat Engine : `Project76Profile.exe+6C129F8`
- Fonctions dans la vtable : environ 15
- Sûreté de l’explication : Mot à mot, incomplet

## Famille

- Parent : [[MovementAgent]]
- Tous les parents : [[MovementAgent]], `BSIntrusiveRefCounted`, [[IMovementPlannerAgent]], [[IPipelineStageInterface]]
- Enfants (4) : [[MovementAgentActorState]], [[MovementPlannerAgentDirectControl]], [[MovementPlannerAgentWarp]], [[SnapshotPlannerAgent]]
