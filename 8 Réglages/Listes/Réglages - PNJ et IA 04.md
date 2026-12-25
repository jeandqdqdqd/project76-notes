---
type: "liste"
---
# Réglages - PNJ et IA 04

Retour : [[Réglages - PNJ et IA]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| [[fCombatDistance]] | Combat des PNJ : distance | 141 | `Project76Profile.exe+8012870` |  |
| [[fCombatDistanceMin]] | Note entre deux combattants : distance sous laquelle l'éloignement ne compte pas | 400 | `Project76Profile.exe+8012ED0` |  |
| `fCombatDiveBombSlowDownDistance` | Combat des PNJ, attaque en piqué : distance de ralentissement | 1024 | `Project76Profile.exe+8006CE0` |  |
| `fCombatDodgeAcceptableThreatScoreMult` | Combat des PNJ, esquive, menace permise : multiplicateur de note | 0.5 | `Project76Profile.exe+8008D40` |  |
| `fCombatDodgeAnimationDistanceOffset` | Combat des PNJ, esquive, animations : décalage de distance | -16 | `Project76Profile.exe+8008D60` |  |
| [[fCombatDodgeAnticipateThreatTime]] | Combat des PNJ, esquive, anticipation : durée de la menace | 2 | `Project76Profile.exe+8008CC0` |  |
| [[fCombatDodgeBufferDistance]] | Combat des PNJ, esquive : distance de réserve | 64 | `Project76Profile.exe+8008D20` |  |
| `fCombatDodgeCheckThreatTime` | Combat des PNJ, esquive, vérification : durée de la menace | 0.1 | `Project76Profile.exe+8008DA0` |  |
| `fCombatEffectiveDistanceAnticipateTime` | Combat des PNJ, distance réelle : durée d'anticipation | 1 | `Project76Profile.exe+80007C0` |  |
| `fCombatEvadeAcceptableThreatScoreMult` | Combat des PNJ, esquive, menace permise : multiplicateur de note | 0.75 | `Project76Profile.exe+8008E40` |  |
| `fCombatEvadeAnimationDistanceOffset` | Combat des PNJ, esquive, animations : décalage de distance | -16 | `Project76Profile.exe+8008F60` |  |
| [[fCombatEvadeAnticipateThreatTime]] | Combat des PNJ, esquive, anticipation : durée de la menace | 1 | `Project76Profile.exe+8008E80` |  |
| [[fCombatEvadeDistance]] | Combat des PNJ, esquive : distance | 256 | `Project76Profile.exe+8008EA0` |  |
| `fCombatEvadeMinDistanceMult` | Combat des PNJ, esquive : multiplicateur de distance minimum | 0.5 | `Project76Profile.exe+8008EC0` |  |
| `fCombatEvadeMinPathDistance` | Combat des PNJ, esquive : distance minimum des chemins | 256 | `Project76Profile.exe+8008E60` |  |
| `fCombatEvadeRestartPathDistance` | Combat des PNJ, esquive, remise à zéro : distance des chemins | 64 | `Project76Profile.exe+8008EE0` |  |
| `fCombatEvadeThreatAngle` | Combat des PNJ, esquive : angle de la menace | 20 | `Project76Profile.exe+8008F00` |  |
| [[fCombatFallbackDistanceMax]] | Combat des PNJ, recul : distance maximum | 256 | `Project76Profile.exe+8002A20` |  |
| `fCombatFallbackDistanceMin` | Combat des PNJ, recul : distance minimum | 96 | `Project76Profile.exe+8002A00` |  |
| `fCombatFallbackMinMovementDistance` | Combat des PNJ, recul : distance minimum de déplacement | 64 | `Project76Profile.exe+8002A40` |  |
| [[fCombatFindAllyAttackLocationDistanceMax]] | Combat des PNJ, recherche, alliés, attaque : distance maximum du lieu | 4096 | `Project76Profile.exe+8008240` |  |
| [[fCombatFindAllyAttackLocationDistanceMin]] | Combat des PNJ, recherche, alliés, attaque : distance minimum du lieu | 256 | `Project76Profile.exe+8008220` |  |
| `fCombatFindAttackLocationAvoidTargetCost` | Combat des PNJ, d'où attaquer, esquive : prix de la cible | 2 | `Project76Profile.exe+80081A0` |  |
| `fCombatFindAttackLocationAvoidTargetRadius` | Combat des PNJ, d'où attaquer, esquive : rayon de la cible | 256 | `Project76Profile.exe+8008180` |  |
| `fCombatFindAttackLocationFindPartnerDistance` | Combat des PNJ, d'où attaquer, recherche : distance à deux | 768 | `Project76Profile.exe+8008160` |  |
| [[fCombatFindAttackLocationGoalHeuristicOutsideRangeMult]] | Combat des PNJ, d'où attaquer, destination, estimation, en extérieur : multiplicateur de portée | 2 | `Project76Profile.exe+80080C0` |  |
| [[fCombatFindAttackLocationGoalHeuristicOutsideRangePenalty]] | Combat des PNJ, d'où attaquer, destination, estimation, en extérieur : pénalité de portée | 1024 | `Project76Profile.exe+80080E0` |  |
| [[fCombatFindAttackLocationMinimumDistance]] | Combat des PNJ, d'où attaquer : distance minimum | 16 | `Project76Profile.exe+80081E0` |  |
| `fCombatFindAttackLocationNearTargetDistance` | Combat des PNJ, d'où attaquer, de près : distance de la cible | 512 | `Project76Profile.exe+8008060` |  |
| `fCombatFindAttackLocationSearchDistanceMax` | Combat des PNJ, d'où attaquer : distance maximum de recherche | 4096 | `Project76Profile.exe+8008140` |  |
| `fCombatFindAttackLocationSearchDistanceMid` | Combat des PNJ, d'où attaquer : distance moyenne de recherche | 2048 | `Project76Profile.exe+8008120` |  |
| `fCombatFindAttackLocationSearchDistanceMin` | Combat des PNJ, d'où attaquer : distance minimum de recherche | 1024 | `Project76Profile.exe+8008100` |  |
| `fCombatFindLateralAttackLocationDistanceMax` | Combat des PNJ, recherche, sur le côté, attaque : distance maximum du lieu | 512 | `Project76Profile.exe+80080A0` |  |
| `fCombatFindLateralAttackLocationDistanceMin` | Combat des PNJ, recherche, sur le côté, attaque : distance minimum du lieu | 64 | `Project76Profile.exe+8008080` |  |
| `fCombatFindPartnerUsingCoverScoreMult` | Combat des PNJ, recherche, à deux, utilisation, à couvert : multiplicateur de note | 0.1 | `Project76Profile.exe+800C360` |  |
| `fCombatFindValidLocationMinDistance` | Combat des PNJ, recherche : distance minimum du lieu permis | 128 | `Project76Profile.exe+8000980` |  |
| `fCombatFlankingAngleOffset` | Combat des PNJ, contournement : décalage d'angle | 22.5 | `Project76Profile.exe+8003C20` |  |
| [[fCombatFlankingAngleOffsetCostMult]] | Combat des PNJ, contournement, angle, décalage : multiplicateur de prix | 10 | `Project76Profile.exe+8003BC0` |  |
| `fCombatFlankingAngleOffsetMax` | Combat des PNJ, contournement : décalage maximum d'angle | 30 | `Project76Profile.exe+8003C40` |  |
| [[fCombatFlankingDirectionDistanceMult]] | Combat des PNJ, contournement, direction : multiplicateur de distance | 0.2 | `Project76Profile.exe+8003C00` |  |
| `fCombatFlankingDirectionDistancePercentMult` | Combat des PNJ, contournement, direction : multiplicateur de distance, en pourcentage | 1 | `Project76Profile.exe+8003D40` |  |
| `fCombatFlankingDirectionDistancePercentRange` | Combat des PNJ, contournement, direction : portée de distance, en pourcentage | 0.5 | `Project76Profile.exe+8003D20` |  |
| [[fCombatFlankingDirectionGoalAngleOffset]] | Combat des PNJ, contournement, direction, destination : décalage d'angle | 15 | `Project76Profile.exe+8003CC0` |  |
| `fCombatFlankingDirectionMult` | Combat des PNJ, contournement : multiplicateur de direction | 10 | `Project76Profile.exe+8003D00` |  |
| [[fCombatFlankingDirectionOffsetCostMult]] | Combat des PNJ, contournement, direction, décalage : multiplicateur de prix | 5 | `Project76Profile.exe+8003BA0` |  |
| `fCombatFlankingDirectionRotateAngleOffset` | Combat des PNJ, contournement, direction, rotation : décalage d'angle | 15 | `Project76Profile.exe+8003CE0` |  |
| `fCombatFlankingDirectionStartAngleCost` | Combat des PNJ, contournement, direction, début : prix d'angle | 256 | `Project76Profile.exe+8003DA0` |  |
| `fCombatFlankingDirectionStartAngleMax` | Combat des PNJ, contournement, direction : angle maximum de début | 30 | `Project76Profile.exe+8003D80` |  |
| `fCombatFlankingDirectionStartAngleMin` | Combat des PNJ, contournement, direction : angle minimum de début | 15 | `Project76Profile.exe+8003D60` |  |
| `fCombatFlankingDisableAttackTime` | Combat des PNJ, contournement, désactivation : durée d'attaque | 1 | `Project76Profile.exe+8004040` |  |
| `fCombatFlankingDistanceMax` | Combat des PNJ, contournement : distance maximum | 1024 | `Project76Profile.exe+8003B40` |  |
| `fCombatFlankingDistanceMin` | Combat des PNJ, contournement : distance minimum | 64 | `Project76Profile.exe+8003B20` |  |
| `fCombatFlankingDistractChanceMax` | Combat des PNJ, contournement : chance maximum de distraction | 1 | `Project76Profile.exe+80040E0` |  |
| `fCombatFlankingDistractChanceMin` | Combat des PNJ, contournement : chance minimum de distraction | 0.33 | `Project76Profile.exe+80040C0` |  |
| `fCombatFlankingDistractDistanceMax` | Combat des PNJ, contournement : distance maximum de distraction | 512 | `Project76Profile.exe+8004160` |  |
| `fCombatFlankingDistractDistanceMin` | Combat des PNJ, contournement : distance minimum de distraction | 64 | `Project76Profile.exe+8004140` |  |
| `fCombatFlankingDistractSwitchDirectionChance` | Combat des PNJ, contournement, distraction, changement : chance de direction | 0.5 | `Project76Profile.exe+80041E0` |  |
| `fCombatFlankingDistractTargetLifeTimeMax` | Combat des PNJ, contournement, distraction : durée maximum de la cible | 20 | `Project76Profile.exe+8004120` |  |
| `fCombatFlankingDistractTargetLifeTimeMin` | Combat des PNJ, contournement, distraction : durée minimum de la cible | 4 | `Project76Profile.exe+8004100` |  |
| [[fCombatFlankingDistractUpdateDistance]] | Combat des PNJ, contournement, distraction : distance de mise à jour | 256 | `Project76Profile.exe+80041C0` |  |
| `fCombatFlankingDistractUpdateTime` | Combat des PNJ, contournement, distraction : durée de mise à jour | 0.5 | `Project76Profile.exe+8004180` |  |
| [[fCombatFlankingDistractUpdateTimeMax]] | Combat des PNJ, contournement, distraction : durée maximum de mise à jour | 5 | `Project76Profile.exe+80041A0` |  |
| `fCombatFlankingGoalAngleFarMax` | Combat des PNJ, contournement, de loin : angle maximum de la destination | 30 | `Project76Profile.exe+8003DE0` |  |
| `fCombatFlankingGoalAngleFarMaxDistance` | Combat des PNJ, contournement, destination, angle : distance maximum de loin | 1024 | `Project76Profile.exe+8003E20` |  |
| `fCombatFlankingGoalAngleFarMin` | Combat des PNJ, contournement, de loin : angle minimum de la destination | 10 | `Project76Profile.exe+8003DC0` |  |
| `fCombatFlankingGoalAngleFarMinDistance` | Combat des PNJ, contournement, destination, angle : distance minimum de loin | 384 | `Project76Profile.exe+8003E00` |  |
| [[fCombatFlankingGoalAngleNear]] | Combat des PNJ, contournement, de près : angle de la destination | 180 | `Project76Profile.exe+8003E40` |  |
| `fCombatFlankingGoalCheckDistanceMax` | Combat des PNJ, contournement, destination : distance maximum de vérification | 512 | `Project76Profile.exe+8003F60` |  |
| `fCombatFlankingGoalCheckDistanceMin` | Combat des PNJ, contournement, destination : distance minimum de vérification | 256 | `Project76Profile.exe+8003F40` |  |
| [[fCombatFlankingGoalCheckDistanceMult]] | Combat des PNJ, contournement, destination, vérification : multiplicateur de distance | 0.75 | `Project76Profile.exe+8003F20` |  |
| [[fCombatFlankingLocationGridSize]] | Combat des PNJ, contournement, lieu : taille de la grille | 32 | `Project76Profile.exe+8003BE0` |  |
| `fCombatFlankingMaxTurnAngleGoal` | Combat des PNJ, contournement, destination : angle maximum de virage | 75 | `Project76Profile.exe+8004020` |  |
| `fCombatFlankingMaxTurnAngleMax` | Combat des PNJ, contournement : angle maximum de virage | 60 | `Project76Profile.exe+8004000` |  |
| `fCombatFlankingMaxTurnAngleMin` | Combat des PNJ, contournement : angle maximum minimum de virage | 45 | `Project76Profile.exe+8003FE0` |  |
| `fCombatFlankingMaxTurnAngleRange` | Combat des PNJ, contournement, virage : portée maximum d'angle | 180 | `Project76Profile.exe+8003FA0` |  |
| `fCombatFlankingMaxTurnAngleStart` | Combat des PNJ, contournement, début : angle maximum de virage | 15 | `Project76Profile.exe+8003FC0` |  |
| [[fCombatFlankingNearDistance]] | Combat des PNJ, contournement : distance de près | 384 | `Project76Profile.exe+8003E60` |  |
| `fCombatFlankingRotateAngle` | Combat des PNJ, contournement : angle de rotation | 135 | `Project76Profile.exe+8003F80` |  |
| [[fCombatFlankingStalkRange]] | Combat des PNJ, contournement : portée de poursuite | 256 | `Project76Profile.exe+8004060` |  |
| [[fCombatFlankingStalkTimeMax]] | Combat des PNJ, contournement : durée maximum de poursuite | 10 | `Project76Profile.exe+80040A0` |  |
| `fCombatFlankingStalkTimeMin` | Combat des PNJ, contournement : durée minimum de poursuite | 0.01 | `Project76Profile.exe+8004080` |  |
| `fCombatFlankingStepDistanceGoalMultMax` | Combat des PNJ, contournement, étape, distance : multiplicateur maximum de la destination | 0.25 | `Project76Profile.exe+8003EC0` |  |
| `fCombatFlankingStepDistanceGoalMultMin` | Combat des PNJ, contournement, étape, distance : multiplicateur minimum de la destination | 0.1 | `Project76Profile.exe+8003EA0` |  |
| `fCombatFlankingStepDistanceMax` | Combat des PNJ, contournement : distance maximum d'étape | 384 | `Project76Profile.exe+8003F00` |  |
| `fCombatFlankingStepDistanceMin` | Combat des PNJ, contournement : distance minimum d'étape | 96 | `Project76Profile.exe+8003EE0` |  |
| [[fCombatFlankingStepDistanceMult]] | Combat des PNJ, contournement, étape : multiplicateur de distance | 0.33 | `Project76Profile.exe+8003E80` |  |
| `fCombatFlankingVarianceMax` | Combat des PNJ, contournement : écart maximum | 0.5 | `Project76Profile.exe+8003B80` |  |
| `fCombatFlankingVarianceMin` | Combat des PNJ, contournement : écart minimum | 0 | `Project76Profile.exe+8003B60` |  |
| `fCombatFleeAllyDistanceMax` | Combat des PNJ, fuite : distance maximum des alliés | 4096 | `Project76Profile.exe+80086E0` |  |
| `fCombatFleeAllyDistanceMin` | Combat des PNJ, fuite : distance minimum des alliés | 1536 | `Project76Profile.exe+80086C0` |  |
| `fCombatFleeAllyRadius` | Combat des PNJ, fuite : rayon des alliés | 64 | `Project76Profile.exe+8008700` |  |
| `fCombatFleeCoverDistanceMax` | Combat des PNJ, fuite : distance maximum à couvert | 2048 | `Project76Profile.exe+80087A0` |  |
| `fCombatFleeCoverDistanceMin` | Combat des PNJ, fuite : distance minimum à couvert | 1024 | `Project76Profile.exe+8008780` |  |
| `fCombatFleeCoverSearchDistance` | Combat des PNJ, fuite, à couvert : distance de recherche | 4096 | `Project76Profile.exe+80087E0` |  |
| `fCombatFleeCoverSearchRadius` | Combat des PNJ, fuite : rayon de recherche à couvert | 3072 | `Project76Profile.exe+80087C0` |  |
| `fCombatFleeDistanceExterior` | Combat des PNJ, fuite, en extérieur : distance | 4096 | `Project76Profile.exe+8008820` |  |
| `fCombatFleeDistanceInterior` | Combat des PNJ, fuite, en intérieur : distance | 2048 | `Project76Profile.exe+8008800` |  |
| `fCombatFleeDoorDistanceMax` | Combat des PNJ, fuite : distance maximum des portes | 1024 | `Project76Profile.exe+8008740` |  |
| `fCombatFleeDoorTargetCheckDistance` | Combat des PNJ, fuite, portes, cible : distance de vérification | 128 | `Project76Profile.exe+8008760` |  |
| `fCombatFleeInitialDoorRestrictChance` | Combat des PNJ, fuite, portes : chance au départ de limite | 0.75 | `Project76Profile.exe+80088C0` | Peut-être |
| [[fCombatFleeLastDoorRestrictTime]] | Combat des PNJ, fuite, portes la dernière fois : durée de limite | 30 | `Project76Profile.exe+8008880` |  |
| `fCombatFleePanicChance` | Combat des PNJ, fuite : chance de la peur | 0.5 | `Project76Profile.exe+80088E0` | Peut-être |
| `fCombatFleeTargetAvoidRadius` | Combat des PNJ, fuite, cible : rayon d'esquive | 256 | `Project76Profile.exe+8008840` |  |
| `fCombatFleeTargetGatherRadius` | Combat des PNJ, fuite, cible : rayon de ramassage | 3072 | `Project76Profile.exe+8008860` |  |
| `fCombatFleeUseDoorChance` | Combat des PNJ, fuite, utilisation : chance des portes | 0.33 | `Project76Profile.exe+8008720` |  |
| `fCombatFleeUseDoorRestrictTime` | Combat des PNJ, fuite, utilisation, portes : durée de limite | 15 | `Project76Profile.exe+80088A0` | Peut-être |
| `fCombatFlightEffectiveDistance` | Combat des PNJ, en vol : distance réelle | 512 | `Project76Profile.exe+80006A0` |  |
| `fCombatFlightMinimumRange` | Combat des PNJ, en vol : portée minimum | 1536 | `Project76Profile.exe+8000680` |  |
| `fCombatFlyingAttackTargetDistanceThreshold` | Combat des PNJ, en vol, attaque, cible : seuil de distance | 256 | `Project76Profile.exe+80071E0` | Peut-être |
| [[fCombatFlyingGroundAttackSearchMul]] | Combat des PNJ, en vol, sol, attaque : multiplicateur de recherche | 3 | `Project76Profile.exe+8007120` |  |
| `fCombatFlyingGroundAttackSearchMult` | Combat des PNJ, en vol, sol, attaque : multiplicateur de recherche | 3 | `Project76Profile.exe+8007080` |  |
| `fCombatFollowTargetAccelerationMult` | Combat des PNJ, suivre la cible : multiplicateur d'accélération | 5 | `Project76Profile.exe+800AA00` |  |
| [[fCombatFollowTargetAvoidDistanceMult]] | Combat des PNJ, suivre la cible, esquive : multiplicateur de distance | 1 | `Project76Profile.exe+800A980` |  |
| `fCombatFollowTargetCheckNearPathDistance` | Combat des PNJ, suivre la cible, vérification, de près : distance des chemins | 96 | `Project76Profile.exe+800AB00` |  |
| [[fCombatFollowTargetCheckNearPathDistanceThreshold]] | Combat des PNJ, suivre la cible, vérification, de près, chemins : seuil de distance | 64 | `Project76Profile.exe+800AB20` |  |
| `fCombatFollowTargetDecelerationMult` | Combat des PNJ, suivre la cible : multiplicateur de ralentissement | 5 | `Project76Profile.exe+800AA20` |  |
| [[fCombatFollowTargetDesiredGoalAngle]] | Combat des PNJ, suivre la cible : angle de la destination voulue | 135 | `Project76Profile.exe+800A920` |  |
| `fCombatFollowTargetLeaderMatchSpeedTime` | Combat des PNJ, suivre la cible, chef ou propriétaire, partie : durée de vitesse | 1 | `Project76Profile.exe+800AA60` |  |
| `fCombatFollowTargetMatchAimDistanceMax` | Combat des PNJ, suivre la cible, partie : distance maximum de visée | 1024 | `Project76Profile.exe+800AAE0` |  |
| `fCombatFollowTargetMatchAimDistanceMin` | Combat des PNJ, suivre la cible, partie : distance minimum de visée | 768 | `Project76Profile.exe+800AAC0` |  |
| `fCombatFollowTargetMatchSpeedTime` | Combat des PNJ, suivre la cible, partie : durée de vitesse | 0.5 | `Project76Profile.exe+800AA40` |  |
| `fCombatFollowTargetMatchStanceDistanceMax` | Combat des PNJ, suivre la cible, partie : distance maximum de la posture | 256 | `Project76Profile.exe+800AAA0` |  |
| `fCombatFollowTargetMatchStanceDistanceMin` | Combat des PNJ, suivre la cible, partie : distance minimum de la posture | 128 | `Project76Profile.exe+800AA80` |  |
| [[fCombatFollowTargetMinDistanceMult]] | Combat des PNJ, suivre la cible : multiplicateur de distance minimum | 0.5 | `Project76Profile.exe+800A9A0` |  |
| `fCombatFollowTargetRetryTime` | Combat des PNJ, suivre la cible : durée d'essais | 3 | `Project76Profile.exe+800A9C0` |  |
| `fCombatFollowTargetStationaryDistanceOffset` | Combat des PNJ, suivre la cible : décalage de distance immobile | 192 | `Project76Profile.exe+800AB60` |  |
| `fCombatFollowTargetStationarySpeedThreshold` | Combat des PNJ, suivre la cible : seuil de vitesse immobile | 64 | `Project76Profile.exe+800AB40` |  |
| `fCombatFollowTargetUpdateTime` | Combat des PNJ, suivre la cible : durée de mise à jour | 0.1 | `Project76Profile.exe+800A9E0` |  |
| `fCombatGroupMemberKilledCommentDistance` | Combat des PNJ, groupe, membres du groupe, mise à mort : distance des commentaires | 1024 | `Project76Profile.exe+8000AE0` |  |
| `fCombatGroupMemberKilledGlanceDistance` | Combat des PNJ, groupe, membres du groupe, mise à mort : distance de regard | 256 | `Project76Profile.exe+8000B00` |  |
| `fCombatGuardFollowBufferDistance` | Combat des PNJ, gardes, suivi : distance de réserve | 384 | `Project76Profile.exe+800F850` | Peut-être |
| [[fCombatHideAttackedTimeThreshold]] | Combat des PNJ, se cacher, attaque : seuil de durée | 1 | `Project76Profile.exe+8000820` |  |
| `fCombatHideFailedTargetDistance` | Combat des PNJ, se cacher, échec : distance de la cible | 128 | `Project76Profile.exe+8008900` |  |
| `fCombatHideFailedTargetLOSDistance` | Combat des PNJ, se cacher, échec, cible : distance de ligne de vue | 384 | `Project76Profile.exe+8008920` |  |
| [[fCombatHidePlayerTeammateDistanceMax]] | Combat des PNJ, se cacher, joueur : distance maximum de l'équipe | 384 | `Project76Profile.exe+8008980` |  |
| [[fCombatHidePlayerTeammateDistanceMid]] | Combat des PNJ, se cacher, joueur : distance moyenne de l'équipe | 256 | `Project76Profile.exe+8008960` |  |
| `fCombatHidePlayerTeammateDistanceMin` | Combat des PNJ, se cacher, joueur : distance minimum de l'équipe | 192 | `Project76Profile.exe+8008940` |  |
| `fCombatHideUnreachableLocationDistance` | Combat des PNJ, se cacher, hors d'atteinte : distance du lieu | 128 | `Project76Profile.exe+8000840` |  |
| [[fCombatHideUnreachableLocationDistancePlayer]] | Combat des PNJ, se cacher, hors d'atteinte, joueur : distance du lieu | 1536 | `Project76Profile.exe+8000860` |  |
| `fCombatHideUnreachableLocationTargetDistanceMult` | Combat des PNJ, se cacher, hors d'atteinte, lieu, cible : multiplicateur de distance | 1 | `Project76Profile.exe+8000880` |  |
| `fCombatHoverOptimalRangeBufferDistance` | Combat des PNJ, en vol, portée idéale : distance de réserve | 256 | `Project76Profile.exe+8006E40` | Peut-être |
| `fCombatHoverStrafeDistanceMin` | Combat des PNJ, en vol : distance minimum de déplacement de côté | 3000 | `Project76Profile.exe+8006F40` | Peut-être |
| `fCombatInventoryDesiredRangeScoreMultMax` | Combat des PNJ, choix de l'équipement, portée voulue : multiplicateur de note maximum | 10 | `Project76Profile.exe+80084E0` |  |
| `fCombatInventoryDesiredRangeScoreMultMid` | Combat des PNJ, choix de l'équipement, portée voulue : multiplicateur moyen de note | 2 | `Project76Profile.exe+80084C0` |  |
| `fCombatInventoryDesiredRangeScoreMultMin` | Combat des PNJ, choix de l'équipement, portée voulue : multiplicateur de note minimum | 1.5 | `Project76Profile.exe+80084A0` |  |
| `fCombatInventoryMaxRangeEquippedBonus` | Combat des PNJ, choix de l'équipement, portée : bonus maximum d'équipement | 384 | `Project76Profile.exe+8008440` |  |
| [[fCombatInventoryMaxRangeScoreMult]] | Combat des PNJ, choix de l'équipement, portée : multiplicateur de note maximum | 0.1 | `Project76Profile.exe+8008460` |  |
| [[fCombatInventoryMeleeEquipRange]] | Combat des PNJ, choix de l'équipement, au corps à corps : portée d'équipement | 256 | `Project76Profile.exe+8008380` |  |
| [[fCombatInventoryMinRangeScoreMult]] | Combat des PNJ, choix de l'équipement, portée : multiplicateur de note minimum | 0.1 | `Project76Profile.exe+8008480` |  |
| `fCombatInventoryMinRangeUnequippedBonus` | Combat des PNJ, choix de l'équipement, portée : bonus minimum d'équipement | 256 | `Project76Profile.exe+8008420` |  |
| [[fCombatInventoryOptimalRangeCollisionOffset]] | Combat des PNJ, choix de l'équipement, portée idéale : décalage des collisions | 1 | `Project76Profile.exe+8008540` |  |
| [[fCombatInventoryOptimalRangeMultMin]] | Combat des PNJ, choix de l'équipement : multiplicateur de portée idéale minimum | 128 | `Project76Profile.exe+8008520` |  |
| [[fCombatInventoryOptimalRangePercent]] | Combat des PNJ, choix de l'équipement : portée idéale, en pourcentage | 0.5 | `Project76Profile.exe+8008500` |  |
| `fCombatInventoryRangedScoreMult` | Combat des PNJ, choix de l'équipement, à distance : multiplicateur de note | 2 | `Project76Profile.exe+8008660` |  |
| [[fCombatInventoryShieldEquipRange]] | Combat des PNJ, choix de l'équipement, protection : portée d'équipement | 256 | `Project76Profile.exe+80083E0` |  |
| [[fCombatInventoryThrownEquipRange]] | Combat des PNJ, choix de l'équipement, lancer : portée d'équipement | 512 | `Project76Profile.exe+80083C0` |  |
| [[fCombatInventoryTorchEquipRange]] | Combat des PNJ, choix de l'équipement, lampe : portée d'équipement | 256 | `Project76Profile.exe+8008400` |  |
| `fCombatLandingSearchDistance` | Combat des PNJ, atterrissage : distance de recherche | 6000 | `Project76Profile.exe+8007160` |  |
| `fCombatLandingZoneDistance` | Combat des PNJ, atterrissage : distance de la zone | 6000 | `Project76Profile.exe+8007140` |  |
| `fCombatLocationTargetRadiusMin` | Combat des PNJ, lieu : rayon minimum de la cible | 10 | `Project76Profile.exe+800F830` | Peut-être |
| `fCombatLowFleeingTargetHitPercent` | Combat des PNJ, fuite bas, cible : impact, en pourcentage | 0.25 | `Project76Profile.exe+800FFD0` | Peut-être |
| `fCombatLowMaxAttackDistance` | Combat des PNJ : distance maximum d'attaque bas | 2048 | `Project76Profile.exe+800FFF0` |  |
| `fCombatLowTargetHitPercent` | Combat des PNJ, cible basse : impact, en pourcentage | 0.5 | `Project76Profile.exe+800FFB0` | Peut-être |
| [[fCombatMagicArmorDistanceMax]] | Combat des PNJ, effets magiques : distance maximum d'armure | 512 | `Project76Profile.exe+80078E0` |  |
| [[fCombatMagicArmorDistanceMin]] | Combat des PNJ, effets magiques : distance minimum d'armure | 256 | `Project76Profile.exe+80078C0` |  |
| [[fCombatMagicBoundItemDistance]] | Combat des PNJ, effets magiques, limite : distance des objets | 1024 | `Project76Profile.exe+8007880` |  |
| [[fCombatMagicCloakDistanceMax]] | Combat des PNJ, effets magiques : distance maximum de l'invisibilité | 384 | `Project76Profile.exe+80077E0` |  |
| [[fCombatMagicCloakDistanceMin]] | Combat des PNJ, effets magiques : distance minimum de l'invisibilité | 128 | `Project76Profile.exe+80077C0` |  |
| [[fCombatMagicDisarmDistance]] | Combat des PNJ, effets magiques : distance de désarmement | 256 | `Project76Profile.exe+8007760` |  |
| [[fCombatMagicInvisibilityDistance]] | Combat des PNJ, effets magiques : distance de l'invisibilité | 1024 | `Project76Profile.exe+8007840` |  |
| [[fCombatMagicParalyzeDistance]] | Combat des PNJ, effets magiques : distance de la paralysie | 384 | `Project76Profile.exe+80079A0` |  |
| `fCombatMagicReanimateDistance` | Combat des PNJ, effets magiques : distance de l'invocation | 1024 | `Project76Profile.exe+8007940` |  |
| `fCombatMagicStaggerDistance` | Combat des PNJ, effets magiques : distance de déséquilibre | 256 | `Project76Profile.exe+8007700` |  |
| `fCombatMagicTargetEffectMinCastTime` | Combat des PNJ, effets magiques, cible : durée minimum de lancement | 10 | `Project76Profile.exe+8007900` | Peut-être |
| `fCombatMagicWardAttackRangeDistance` | Combat des PNJ, effets magiques, protection, attaque : distance de portée | 384 | `Project76Profile.exe+8007600` |  |
| [[fCombatMaintainOptimalRangeCheckPathTime]] | Combat des PNJ, garder la bonne distance, vérification : durée des chemins | 0.5 | `Project76Profile.exe+8003620` |  |
| `fCombatMaintainOptimalRangeDelayTime` | Combat des PNJ, garder la bonne distance : durée de délai | 3 | `Project76Profile.exe+8003660` |  |
| `fCombatMaintainOptimalRangeDistanceMin` | Combat des PNJ, garder la bonne distance : distance minimum | 64 | `Project76Profile.exe+8003640` |  |
| `fCombatMaintainOptimalRangeFullSpeedRadius` | Combat des PNJ, garder la bonne distance : rayon au total de vitesse | 1536 | `Project76Profile.exe+8003600` |  |
| `fCombatMaintainOptimalRangeLateralAimAngleMax` | Combat des PNJ, garder la bonne distance, sur le côté : angle maximum de visée | 12 | `Project76Profile.exe+8003540` |  |
| `fCombatMaintainOptimalRangeLateralAimAngleMin` | Combat des PNJ, garder la bonne distance, sur le côté : angle minimum de visée | 4 | `Project76Profile.exe+8003520` |  |
| `fCombatMaintainOptimalRangeLateralHeadingAngle` | Combat des PNJ, garder la bonne distance, sur le côté : angle de direction | 1 | `Project76Profile.exe+8003580` | Peut-être |
| `fCombatMaintainOptimalRangeLateralRotateMult` | Combat des PNJ, garder la bonne distance, sur le côté : multiplicateur de rotation | 2 | `Project76Profile.exe+8003560` |  |
| `fCombatMaintainOptimalRangeLocationWidthMult` | Combat des PNJ, garder la bonne distance, lieu : multiplicateur de largeur | 2 | `Project76Profile.exe+8003440` |  |
| `fCombatMaintainOptimalRangeMaxBackwardAngle` | Combat des PNJ, garder la bonne distance : angle maximum vers l'arrière | 60 | `Project76Profile.exe+80033C0` |  |
| `fCombatMaintainOptimalRangeMaxForwardAngle` | Combat des PNJ, garder la bonne distance : angle maximum vers l'avant | 30 | `Project76Profile.exe+80033A0` |  |
| [[fCombatMaintainOptimalRangeMinBackwardDistance]] | Combat des PNJ, garder la bonne distance : distance minimum vers l'arrière | 64 | `Project76Profile.exe+8003400` |  |
| [[fCombatMaintainOptimalRangeMinForwardDistance]] | Combat des PNJ, garder la bonne distance : distance minimum vers l'avant | 512 | `Project76Profile.exe+80033E0` |  |
| `fCombatMaintainOptimalRangeOffsetAngle` | Combat des PNJ, garder la bonne distance : angle de décalage | 8 | `Project76Profile.exe+80034E0` |  |
| `fCombatMaintainOptimalRangeOffsetMaxRotateMult` | Combat des PNJ, garder la bonne distance, décalage : multiplicateur de rotation maximum | 0.5 | `Project76Profile.exe+8003500` |  |
| `fCombatMaintainOptimalRangeRepathBackwardDistance` | Combat des PNJ, garder la bonne distance, chemins : distance vers l'arrière | 256 | `Project76Profile.exe+8003480` | Peut-être |
| [[fCombatMaintainOptimalRangeRepathForwardDistance]] | Combat des PNJ, garder la bonne distance, chemins : distance vers l'avant | 128 | `Project76Profile.exe+8003460` |  |
| [[fCombatMaintainOptimalRangeRepathMinDistance]] | Combat des PNJ, garder la bonne distance : distance minimum des chemins | 192 | `Project76Profile.exe+80034A0` |  |
| [[fCombatMaintainOptimalRangeRepathTime]] | Combat des PNJ, garder la bonne distance : durée des chemins | 2.5 | `Project76Profile.exe+80034C0` |  |
| [[fCombatMaintainOptimalRangeStopMultBackward]] | Combat des PNJ, garder la bonne distance, vers l'arrière : multiplicateur de fin | 0.25 | `Project76Profile.exe+80036A0` |  |
| [[fCombatMaintainOptimalRangeStopMultForward]] | Combat des PNJ, garder la bonne distance, vers l'avant : multiplicateur de fin | 0.75 | `Project76Profile.exe+8003680` |  |
| `fCombatMaintainOptimalRangeSwitchDirectionAimAngle` | Combat des PNJ, garder la bonne distance, changement, direction : angle de visée | 1 | `Project76Profile.exe+80035A0` |  |
| [[fCombatMaintainOptimalRangeSwitchDirectionAngle]] | Combat des PNJ, garder la bonne distance, changement : angle de direction | 2 | `Project76Profile.exe+80035C0` |  |
| [[fCombatMaintainOptimalRangeSwitchDirectionThresholdAngle]] | Combat des PNJ, garder la bonne distance, changement, direction : angle de seuil | 1 | `Project76Profile.exe+80035E0` |  |
| [[fCombatMantleCollisionQueryDistance]] | Combat des PNJ, escalade, collisions : distance de vérification | 64 | `Project76Profile.exe+80052A0` |  |
