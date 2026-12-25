---
type: "classe"
role: "Décide de la direction et de la vitesse d'un personnage"
parent: "MovementAgent"
categorie: "Déplacements"
vtable: "0x146C129F8"
---
# MovementPlannerAgent

Système : [[Déplacements et téléportation]] · Catégorie : [[Classes - Déplacements]]

Décide de la direction et de la vitesse d'un personnage.

- Vtable IDA : `0x146C129F8`
- Vtable Cheat Engine : `Project76Profile.exe+6C129F8`
- Fonctions dans la vtable : environ 15
- Sûreté de l’explication : D'après le nom

## Famille

- Parent : [[MovementAgent]]
- Tous les parents : [[MovementAgent]], `BSIntrusiveRefCounted`, [[IMovementPlannerAgent]], [[IPipelineStageInterface]]
- Enfants (4) : [[MovementAgentActorState]], [[MovementPlannerAgentDirectControl]], [[MovementPlannerAgentWarp]], [[SnapshotPlannerAgent]]
