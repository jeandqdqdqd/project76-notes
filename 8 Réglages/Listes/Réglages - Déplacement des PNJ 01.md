---
type: "liste"
---
# Réglages - Déplacement des PNJ 01

Retour : [[Réglages - Déplacement des PNJ]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `bAllowPathToFurniture:Pathfinding` | Chemins des PNJ. Autorise : vers les meubles (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FE36A8` |  |
| `bAttemptMovementTransitionAnimations:Pathfinding` | Chemins des PNJ, essais, déplacement, transition. Option : les animations (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816C618` |  |
| `bAttemptTurnToRunAnimations:Pathfinding` | Chemins des PNJ, essais, virage avant course. Option : les animations (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816C5F8` |  |
| `bAvoidBoxTriggersFailure:Pathfinding` | Chemins des PNJ, esquive, boîte, déclenchement. Option : échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+816C2A0` |  |
| `bAvoidNodesMustBeIncludedInNavmeshBounds:Pathfinding` | Chemins des PNJ, esquive, points, « Included » demandé dans les surfaces de déplacement. Option : limite (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169FC8` |  |
| `bBackgroundNavmeshUpdate:Pathfinding` | Chemins des PNJ, arrière-plan, surfaces de déplacement. Option : mise à jour (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8030CD0` |  |
| `bBackgroundPathing:Pathfinding` | Chemins des PNJ, arrière-plan. Option : les chemins (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169900` |  |
| `bBuildPathsThroughNoNameDoors:Pathfinding` | Chemins des PNJ, « Through » sans le texte. Crée : les portes (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FE8A08` |  |
| `bCallstacksEmitPathNames:General` | Général, appels, lueur, chemins. Option : le texte (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8059D80` |  |
| `bCancelWaitingOnHavokTask:Pathfinding` | Chemins des PNJ, tâches de fond. Option : attente d'interruption sur la physique (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169BC0` |  |
| `bCancelWaitingOnHavokTaskBecauseExpired:Pathfinding` | Chemins des PNJ, interruption, attente, tâches de fond. Option : délai avant abandon de raison sur la physique (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169C00` |  |
| `bCheckForExpiredRequestWhilePaused:Pathfinding` | Chemins des PNJ, demande pendant pause. Vérifie : délai avant abandon (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169B20` |  |
| `bCheckForMissingPathsWhileDumpingWaitingToPause:Pathfinding` | Chemins des PNJ. Vérifie : attente pour les chemins manquants pendant le journal technique avant pause (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169B40` |  |
| `bCleanupUnreferencedNavMeshes:Pathfinding` | Chemins des PNJ, suppression. Option : les surfaces de déplacement inutilisée (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169C20` |  |
| `bCleanupUnreferencedNavMeshesWithLock:Pathfinding` | Chemins des PNJ, suppression. Option : les surfaces de déplacement inutilisée avec verrouillage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169C40` |  |
| `bContinueTweeingAfterTweenerEnd:Pathfinding` | Chemins des PNJ, suite, transition douce après transition douce. Option : fin (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816C4E8` |  |
| `bCreateDebugInfo:Pathfinding` | Chemins des PNJ, tests. Crée : les données (1 = oui, 0 = non) | 0 | `Project76Profile.exe+816B3F0` |  |
| `bCutDoors:Pathfinding` | Chemins des PNJ, coupure. Option : les portes (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8030D30` |  |
| `bDebugHighPathingCost:Pathfind` | Chemins des PNJ. Teste : prix des chemins hauts (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031168` | Peut-être |
| `bDebugHighPathingHeuristic:Pathfind` | Chemins des PNJ, chemins hauts. Teste : estimation (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031188` | Peut-être |
| `bDebugHighPathingSolution:Pathfind` | Chemins des PNJ, chemins hauts. Teste : le calcul (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031028` |  |
| `bDebugPathingActorRotation:Pathfind` | Chemins des PNJ. Teste : rotation des personnages (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80310C8` |  |
| `bDebugPathingAvoidNodes:Pathfind` | Chemins des PNJ, esquive. Teste : les points (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031128` |  |
| `bDebugPathingCost:Pathfind` | Chemins des PNJ. Teste : prix (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80310E8` | Peut-être |
| `bDebugPathingHeuristic:Pathfind` | Chemins des PNJ. Teste : estimation (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031108` | Peut-être |
| `bDebugPathingLookAtPoint:Pathfind` | Chemins des PNJ. Teste : regard sur points (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031068` |  |
| `bDebugPathingRequest:Pathfind` | Chemins des PNJ. Teste : demande (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8030FE8` |  |
| `bDebugPathingRotateGoal:Pathfind` | Chemins des PNJ, destination. Teste : rotation (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80310A8` |  |
| `bDebugPathingSolution:Pathfind` | Chemins des PNJ. Teste : le calcul (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031008` |  |
| `bDebugPathingTether:Pathfind` | Chemins des PNJ. Teste : distance d'attache (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031088` |  |
| `bDebugSmoothingData:Pathfind` | Chemins des PNJ, données. Teste : adoucissement (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031148` | Peut-être |
| `bDebugTangents:Pathfind` | Chemins des PNJ. Teste : le relief (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8031048` |  |
| `bDenyRequestsWhileWaitingToPause:Pathfinding` | Chemins des PNJ. Empêche : demande pendant attente avant pause (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169A60` |  |
| `bDisableUnloadedPaths:Pathfinding` | Chemins des PNJ, suppression. Désactive : les chemins (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169920` |  |
| `bDoWarpFading:Pathing` | Chemins des PNJ. Option : atténuation de voyage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805FA78` |  |
| `bDrawAvailableSpaceRequests:Pathfinding` | Chemins des PNJ, demande. Affiche : espace disponible (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8030E70` |  |
| `bEnableBSPathingLocationPrintDebugText:Pathfinding` | Chemins des PNJ, « BS », lieu, écriture, tests. Active : le texte (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169538` |  |
| `bEnableDynamicNavmesh:Navmesh` | Navmesh. Active : les surfaces de déplacement dynamique (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FE0720` |  |
| `bEWS_UseNavmeshDistanceCheck` | Vagues d'ennemis, utilisation, vérification. Option : distance des surfaces de déplacement (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FD0700` | Peut-être |
| `bFacePathVector:Pathfinding` | Chemins des PNJ, visage. Option : vecteur (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816BBE0` | Peut-être |
| `bFixNavmeshInfosOnLoad:Pathfinding` | Chemins des PNJ, usure et réparation, surfaces de déplacement. Option : les données sur chargement (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8030C08` |  |
| `bFixPortalEdgeindices:NavMeshGeneration` | Zones de marche des PNJ, usure et réparation, passages. Option : « Edgeindices » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80303B8` |  |
| `bFlightFavorXYCorrectionOnPathFailure:Pathfinding` | Chemins des PNJ, vol, échec. Option : correction de faveur sur les chemins, axes X et Y (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80316F0` |  |
| `bGlobalNavMeshCheck:NavMeshGeneration` | Zones de marche des PNJ, surfaces de déplacement. Option : vérification en général (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8030498` |  |
| `bGlobalNavMeshCheckDeleteWarningTriangles:NavMeshGeneration` | Zones de marche des PNJ, surfaces de déplacement, vérification, suppression, alerte. Option : les modèles 3D en général (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80304B8` |  |
| `bGlobalNavMeshGridFix:NavMeshGeneration` | Zones de marche des PNJ, surfaces de déplacement, grille. Option : usure et réparation en général (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80304D8` | Peut-être |
| `bGraphOnlySpeeds:PathingDebug` | Chemins des PNJ (test), graphe d'animation. Option : vitesse d'uniquement (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80605C0` |  |
| `bIgnoreExpiredPathingRequests:Pathfinding` | Chemins des PNJ, demande. Ignore : délai avant abandon (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169980` |  |
| `bLogQuestTargetPathBuilds:Pathing` | Chemins des PNJ, quêtes, cible. Note dans les journaux : les configurations (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FF7AF0` | Peut-être |
| `bLogRadioManagerPathBuilds:Pathing` | Chemins des PNJ, radio, gestion. Note dans les journaux : les configurations (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804E5F8` | Peut-être |
| `bPathFollowerTweenBackToPathCenter:Pathfinding` | Chemins des PNJ, compagnons, vers l'arrière vers les chemins, du centre. Option : transition douce (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816CFB0` |  |
| `bPreloadPlayerFlyMountPathCells:General` | Général, joueur, vol, monture, chemins. Charge : les cellules (zones du monde) (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805D9A8` |  |
| `bProfiledRequest_Builders_CumulateCalls:Pathfinding` | Chemins des PNJ, mesures de performance, demande, construction, accumulation. Option : les appels (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169738` | Peut-être |
| `bProfiledRequest_Builders_EnableGraph:Pathfinding` | Chemins des PNJ, mesures de performance, demande, construction, activation. Option : le graphe d'animation (1 = oui, 0 = non) | 0 | `Project76Profile.exe+81696F8` | Peut-être |
| `bProfiledRequest_Builders_EnableTraces:Pathfinding` | Chemins des PNJ, mesures de performance, demande, construction, activation. Option : les tests de ligne droite (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169718` | Peut-être |
| `bProfiledRequest_Custom_CumulateCalls:Pathfinding` | Chemins des PNJ, mesures de performance, demande, accumulation personnalisé. Option : les appels (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169798` | Peut-être |
| `bProfiledRequest_Custom_EnableGraph:Pathfinding` | Chemins des PNJ, mesures de performance, demande, activation personnalisée. Option : le graphe d'animation (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169758` | Peut-être |
| `bProfiledRequest_Custom_EnableTraces:Pathfinding` | Chemins des PNJ, mesures de performance, demande, activation personnalisée. Option : les tests de ligne droite (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169778` | Peut-être |
| `bProfiledRequest_Filter_ClosePoint:Pathfinding` | Chemins des PNJ, mesures de performance, demande, tri, de près. Option : points (1 = oui, 0 = non) | 1 | `Project76Profile.exe+81696B8` | Peut-être |
| `bProfiledRequest_Filter_Generic:Pathfinding` | Chemins des PNJ, mesures de performance, demande. Option : tri en général (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169698` | Peut-être |
| `bProfiledRequest_Filter_SpawnPointMap:Pathfinding` | Chemins des PNJ, mesures de performance, demande, tri, apparition, points. Option : la carte (1 = oui, 0 = non) | 1 | `Project76Profile.exe+81696D8` | Peut-être |
| `bProfiledRequest_FilterByType_All:Pathfinding` | Chemins des PNJ, mesures de performance, demande, dans tous les cas. Option : tri par type (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169678` | Peut-être |
| `bProfiledRequest_LogDumps:Pathfinding` | Chemins des PNJ, mesures de performance, demande. Option : le journal technique (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169658` | Peut-être |
| `bProfiledRequest_LogSpikes:Pathfinding` | Chemins des PNJ, mesures de performance, demande, journal technique. Option : les pics (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8169638` | Peut-être |
| `bRangingDebugDraw:Pathfinding` | Chemins des PNJ, tests, rendu. Option : portée (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FCDA28` |  |
| `bShouldTryPathEndIdles:Pathfinding` | Chemins des PNJ, essais, fin. Option : les animations d'attente (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816B670` |  |
| `bShouldTurnBackToPathDuringFollow:Pathfinding` | Chemins des PNJ, vers l'arrière vers les chemins pendant suivi. Option : virage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816B650` |  |
| `bSHowCurvature:PathingDebug` | Chemins des PNJ (test). Option : courbe de durée, en secondes (1 = oui, 0 = non) | 0 | `Project76Profile.exe+816B280` |  |
| `bShowRadius:PathingDebug` | Chemins des PNJ (test). Affiche : rayon (1 = oui, 0 = non) | 0 | `Project76Profile.exe+816B260` |  |
| `bShowTangents:PathingDebug` | Chemins des PNJ (test). Affiche : le relief (1 = oui, 0 = non) | 0 | `Project76Profile.exe+816B2E0` |  |
| `bStaticAvoidanceTriggerMovementBlocked:Pathfinding` | Chemins des PNJ, esquive immobile, déclenchement, déplacement. Option : parade (1 = oui, 0 = non) | 0 | `Project76Profile.exe+816BA58` |  |
| `bUseActorAvoidance:Pathfinding` | Chemins des PNJ, personnages. Utilise : esquive (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816BEC8` |  |
| `bUseActorAvoidBox:Pathfinding` | Chemins des PNJ, personnages, esquive. Utilise : la boîte (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816C260` |  |
| `bUseAnimationDrivenSnapshotTweener:Pathfinding` | Chemins des PNJ, animations, « Driven », états envoyés par le réseau. Utilise : transition douce (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816C730` |  |
| `bUseCompanionWarping:Pathfinding` | Chemins des PNJ, compagnons. Utilise : voyage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8035368` |  |
| `bUseLegacyHeuristics:Pathfinding` | Chemins des PNJ. Utilise : estimation ancien (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8169FE8` |  |
| `bUseNavmeshRaycastRange:Pathfinding` | Chemins des PNJ, surfaces de déplacement. Utilise : portée des tests de ligne droite (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCDC88` |  |
| `bUsePathDerivedCompanionWarping:Pathfinding` | Chemins des PNJ, « Derived », compagnons. Utilise : voyage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8035388` |  |
| `bUseRayCasts:Pathfinding` | Chemins des PNJ. Utilise : les tests de ligne droite (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816B410` |  |
| `bUseStraightLineCheckFirst:Pathfinding` | Chemins des PNJ, en ligne droite, parole, vérification. Utilise : premier (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816B3D0` |  |
| `bUseTangentSmoothing:Pathfinding` | Chemins des PNJ. Utilise : adoucissement du relief (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816B430` |  |
| `bUseTweenedAnimations:Pathfinding` | Chemins des PNJ, transition douce. Utilise : les animations (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816AD68` |  |
| `bUseVelocityObstacles:Pathfinding` | Chemins des PNJ, obstacles. Utilise : vitesse (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C4C0` |  |
| `bValidateTravelCommand:Pathing` | Chemins des PNJ, voyage. Vérifie : les ordres (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805E408` |  |
| `bWarnIfHighLevelSearchFails:Pathfinding` | Chemins des PNJ, recherche, échec. Avertit : niveau (1 = oui, 0 = non) | 0 | `Project76Profile.exe+816B198` |  |
| `bWarpOnConsecutiveFailures:Pathfinding` | Chemins des PNJ, voyage sur accumulation. Option : échec (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805FA98` |  |
| [[fAcceptableErrorRatio\|fAcceptableErrorRatio:Pathfinding]] | Chemins des PNJ : coefficient des erreurs permis | 0.9 | `Project76Profile.exe+816BAD8` |  |
| [[fActivateDoorFailedTimer\|fActivateDoorFailedTimer:Pathing]] | Chemins des PNJ, activation, portes : minuteur d'échec | 5 | `Project76Profile.exe+805D2A0` |  |
| [[fAIEscortFastTravelMaxDistFromPath]] | PNJ, escorte : distance maximum de voyage depuis les chemins | 5000 | `Project76Profile.exe+7FFCFC8` |  |
| `fAimAssistADSMultiplierInnerSteeringRing` | Aide à la visée, côté intérieur, virage, anneau : multiplicateur de visée dans le viseur | 1 | `Project76Profile.exe+8015250` |  |
| `fAimAssistADSMultiplierOuterSteeringRing` | Aide à la visée, côté extérieur, virage, anneau : multiplicateur de visée dans le viseur | 1 | `Project76Profile.exe+8015270` |  |
| `fAimAssistADSMultiplierSteeringDegPerSec` | Aide à la visée, virage, par seconde : multiplicateur de visée dans le viseur, en degrés | 1 | `Project76Profile.exe+80152B0` |  |
| `fAimAssistADSSnapSteeringMultiplier` | Aide à la visée, visée dans le viseur, alignement : multiplicateur de virage | 2.5 | `Project76Profile.exe+8015130` |  |
| `fAimAssistADSSnapSteeringMultiplierInnerRing` | Aide à la visée, visée dans le viseur, alignement, côté intérieur, anneau : multiplicateur de virage | 600 | `Project76Profile.exe+80151D0` |  |
| `fAimAssistADSSnapSteeringMultiplierOuterRing` | Aide à la visée, visée dans le viseur, alignement, côté extérieur, anneau : multiplicateur de virage | 1750 | `Project76Profile.exe+80151F0` |  |
| `fAimAssistInnerSteeringRing` | Aide à la visée, côté intérieur, virage : l'anneau | 600 | `Project76Profile.exe+80150B0` |  |
| `fAimAssistNoSteering` | Aide à la visée : sans virage | 1 | `Project76Profile.exe+8015190` |  |
| `fAimAssistOuterSteeringRing` | Aide à la visée, côté extérieur, virage : l'anneau | 1750 | `Project76Profile.exe+80150D0` |  |
| `fAimAssistSteeringDegPerSec` | Aide à la visée, par seconde : virage, en degrés | 1 | `Project76Profile.exe+8015070` |  |
| [[fAIMoveDistanceToRecalcFollowPath]] | PNJ, mise à jour, suivi, chemins : distance de déplacement | 300 | `Project76Profile.exe+7FFCF28` |  |
| `fAIMoveDistanceToRecalcTravelPath` | PNJ, mise à jour, voyage, chemins : distance de déplacement | 300 | `Project76Profile.exe+7FFCEE8` |  |
| `fAngleGainRotationSpeedMinScale:Pathfinding` | Chemins des PNJ, angle, hausse, rotation : échelle minimum de vitesse | 0.5 | `Project76Profile.exe+816C0C8` |  |
| `fAngleGainSpeedMinScale:Pathfinding` | Chemins des PNJ, angle, hausse : échelle minimum de vitesse | 0.75 | `Project76Profile.exe+816C0A8` |  |
| [[fAvoidanceDistanceRadiusMult\|fAvoidanceDistanceRadiusMult:Pathfinding]] | Chemins des PNJ, esquive, distance : multiplicateur de rayon | 1 | `Project76Profile.exe+816B610` |  |
| `fAvoidanceTimeDelta:Pathfinding` | Chemins des PNJ, esquive : écart de durée | 3 | `Project76Profile.exe+816BF48` |  |
| `fAvoidNodeCost:Pathfinding` | Chemins des PNJ, esquive : prix des points | 24 | `Project76Profile.exe+816BFC8` |  |
| [[fAvoidNodeRadiusAdd\|fAvoidNodeRadiusAdd:Pathfinding]] | Chemins des PNJ, esquive, ajout : rayon des points | 11 | `Project76Profile.exe+816BFA8` |  |
| `fAvoidPlayerDistance` | Esquive : distance du joueur | 100 | `Project76Profile.exe+7FFB228` |  |
| `fAvoidPreferredTriangleCrossingMultiplier:Pathfinding` | Chemins des PNJ, esquive, modèles 3D voulus : multiplicateur de traversée | 10 | `Project76Profile.exe+816B090` |  |
| [[fAvoidPreferredTriangleMultiplier\|fAvoidPreferredTriangleMultiplier:Pathfinding]] | Chemins des PNJ, esquive : multiplicateur des modèles 3D voulus | 3 | `Project76Profile.exe+816B070` |  |
| `fBackPedalAngle:Pathfinding` | Chemins des PNJ, vers l'arrière : angle de « Pedal » | 160 | `Project76Profile.exe+816B510` |  |
| `fBadTriangleMultiplier:Pathfinding` | Chemins des PNJ : multiplicateur des modèles 3D moins bonne | 100 | `Project76Profile.exe+816B0B0` |  |
| `fCombatCoveredPathSuppressiveFireSuppressorAimAngle` | Combat des PNJ, à couvert, tir de couverture, silencieux : angle de visée | 30 | `Project76Profile.exe+8006AC0` |  |
| `fCombatCoveredPathSuppressiveFireSuppressorDistance` | Combat des PNJ, à couvert, tir de couverture : distance de silencieux | 1024 | `Project76Profile.exe+8006A60` |  |
| `fCombatCoveredPathSuppressiveFireSuppressorHeadingAngle` | Combat des PNJ, à couvert, tir de couverture, silencieux : angle de direction | 45 | `Project76Profile.exe+8006AA0` |  |
| [[fCombatCoveredPathSuppressiveFireSuppressorTimeLimit]] | Combat des PNJ, à couvert, tir de couverture, silencieux : limite de durée | 5 | `Project76Profile.exe+8006A80` |  |
| [[fCombatFollowTargetAvoidAimConeAngle]] | Combat des PNJ, suivre la cible, esquive, visée : angle de cône | 90 | `Project76Profile.exe+800A960` |  |
| `fCriticalPathDistanceForCompanionWarping:Pathfinding` | Chemins des PNJ, coup critique, compagnons, voyage : distance des chemins | 6000 | `Project76Profile.exe+80353E8` |  |
| `fDefaultAvoidBoxAvoidNodeRadius:Pathfinding` | Chemins des PNJ, esquive, boîte : rayon par défaut des points | 32 | `Project76Profile.exe+816C280` |  |
| `fDefaultAvoidNodeCost:Pathfinding` | Chemins des PNJ, esquive : prix par défaut des points | 32 | `Project76Profile.exe+816BAF8` |  |
| `fDefaultPreferredFactor:Pathfinding` | Chemins des PNJ : coefficient voulu par défaut | 0.5 | `Project76Profile.exe+816CE60` |  |
| `fDefaultStaticAvoidNodeRadius:Pathfinding` | Chemins des PNJ, esquive immobile : rayon par défaut des points | 32 | `Project76Profile.exe+816BB18` |  |
| [[fDefaultTangentSmoothingFactor\|fDefaultTangentSmoothingFactor:Pathfinding]] | Chemins des PNJ, relief : coefficient d'adoucissement par défaut | 1 | `Project76Profile.exe+816CE80` |  |
| `fDefaultTimeAheadToCalculateGoal:Pathfinding` | Chemins des PNJ, vers l'avant avant calcul, destination : durée par défaut | 2 | `Project76Profile.exe+802DC88` |  |
| [[fDefaultZBias\|fDefaultZBias:PathingDebug]] | Chemins des PNJ (test) : petit décalage par défaut, axe Z | 50 | `Project76Profile.exe+816B220` |  |
| [[fDistanceModForInteriorCompanionWarping\|fDistanceModForInteriorCompanionWarping:Pathfinding]] | Chemins des PNJ, compagnons, voyage : correction de distance pour en intérieur | 0.5 | `Project76Profile.exe+8035408` |  |
| `fDistanceToCheck:Pathfinding` | Chemins des PNJ, vérification : distance | 100 | `Project76Profile.exe+802DC48` |  |
| `fDistanceToCollision: NavMesh` | Zones de marche des PNJ, collisions : distance | 32 | `Project76Profile.exe+8030398` | Peut-être |
| `fDistanceToStopMultiplierToBuildNewPath:Pathfinding` | Chemins des PNJ, distance, chemins nouveaus : multiplicateur de fin avant construction | 1.2 | `Project76Profile.exe+802DC68` |  |
| `fDistFromPathForFollowingRadiusMult:Pathfinding` | Chemins des PNJ, distance : multiplicateur de rayon depuis les chemins pour suivi | 4 | `Project76Profile.exe+816CF90` |  |
| [[fDropDownLedgeMaxXYJumpDistance\|fDropDownLedgeMaxXYJumpDistance:Pathfinding]] | Chemins des PNJ, objets lâchés, vers le bas, escalade : distance maximum de saut, axes X et Y | 150 | `Project76Profile.exe+816CB18` |  |
| `fEdgeDistFromVert: NavMesh` | Zones de marche des PNJ : distance du bord depuis à la verticale | 10 | `Project76Profile.exe+80309A0` | Peut-être |
| `fEdgeHighAlpha: NavMesh` | Zones de marche des PNJ : opacité haute du bord | 0.5 | `Project76Profile.exe+8030A40` |  |
| `fEdgeLowAlpha: NavMesh` | Zones de marche des PNJ : opacité basse du bord | 0.5 | `Project76Profile.exe+8030A20` |  |
| `fEdgeThickness: NavMesh` | Zones de marche des PNJ : largeur du bord | 10 | `Project76Profile.exe+8030980` | Peut-être |
| [[fExpensiveDoorCost\|fExpensiveDoorCost:Pathfinding]] | Chemins des PNJ, portes : prix | 30000 | `Project76Profile.exe+8031278` |  |
| `fFindMaxSpeedMinParamIncrementPercent:Pathfinding` | Chemins des PNJ, recherche, vitesse : hausse maximum minimum des réglages, en pourcentage | 0.1 | `Project76Profile.exe+8169EA8` |  |
| `fFlightBankScale:Pathfinding` | Chemins des PNJ, vol : échelle de l'inclinaison | 1 | `Project76Profile.exe+816BE08` |  |
| `fFlightDistToStopGoalForEaseIn:Pathfinding` | Chemins des PNJ, vol, destination pour adoucissement : distance avant fin | 400 | `Project76Profile.exe+816BDA8` |  |
| `fFlightLandingSearchRadiusBaseDefault:Pathfinding` | Chemins des PNJ, vol : rayon de recherche de base par défaut d'atterrissage | 550 | `Project76Profile.exe+80316D0` |  |
| [[fFlightLandingSearchStartDist\|fFlightLandingSearchStartDist:Pathfinding]] | Chemins des PNJ, vol, atterrissage, recherche : distance de début | 4096 | `Project76Profile.exe+805D2C0` |  |
| `fFlightPathFaceTargetDistScale:Pathfinding` | Chemins des PNJ, vol, visage, cible : échelle de distance | 1.75 | `Project76Profile.exe+816BD48` |  |
| `fFlightSpeedGain:Pathfinding` | Chemins des PNJ, vol : hausse de vitesse | 0.03 | `Project76Profile.exe+816BD68` |  |
| `fFlightStopGoalEaseInGain:Pathfinding` | Chemins des PNJ, vol, fin, dans hausse : adoucissement de la destination | 0.1 | `Project76Profile.exe+816BDE8` |  |
| `fFlightStopGoalEaseInScale:Pathfinding` | Chemins des PNJ, vol, fin, dans échelle : adoucissement de la destination | 0.1 | `Project76Profile.exe+816BDC8` |  |
| `fFlightTweenGain:Pathfinding` | Chemins des PNJ, vol : hausse de transition douce | 0.1 | `Project76Profile.exe+816BD88` |  |
| `fFollowerTeleportOffsetFudge:Pathfinding` | Chemins des PNJ, compagnons, voyage : marge d'erreur de décalage | 30 | `Project76Profile.exe+805C7E0` |  |
| `fHavokRequestUpdateTimeMs:Pathfinding` | Chemins des PNJ, physique, demande : durée de mise à jour, en millisecondes | 10 | `Project76Profile.exe+8169C60` |  |
| `fINIDetectDoorsForPathingTime:Pathing` | Chemins des PNJ, « INI », détection, portes pour les chemins : durée | 0.5 | `Project76Profile.exe+805D260` | Peut-être |
| `fLedgeBoxHalfHeight: NavMesh` | Zones de marche des PNJ, escalade : hauteur à moitié de la boîte | 25 | `Project76Profile.exe+80309C0` | Peut-être |
| `fLedgeJumpHeightBuffer:Pathfinding` | Chemins des PNJ, escalade, saut : réserve de hauteur | 16 | `Project76Profile.exe+81697F8` |  |
| `fLinkageConnectionArrowSize: NavMesh` | Zones de marche des PNJ, « Linkage », connexion : taille des flèches | 0.5 | `Project76Profile.exe+8030A60` |  |
| `fLookAtPointZOffset:Pathfinding` | Chemins des PNJ, regard des personnages : décalage de points, axe Z | 30 | `Project76Profile.exe+805C0E0` |  |
| `fMaxAcceptablePercentDesiredSpeed:Pathfinding` | Chemins des PNJ : vitesse permise voulue maximum, en pourcentage | 2 | `Project76Profile.exe+816AC30` |  |
| `fMaxAcceptablePercentStartSpeed:Pathfinding` | Chemins des PNJ : vitesse maximum de début permis, en pourcentage | 2 | `Project76Profile.exe+816AC50` |  |
| `fMaxAngleToConsiderFacingAndDirectionAligned:Pathfinding` | Chemins des PNJ, prise en compte, de face et direction, alignement : angle maximum | 0.75 | `Project76Profile.exe+816C5D8` |  |
| `fMaxAngleToCrossBlend:Pathfinding` | Chemins des PNJ, transition croisée : angle maximum | 45 | `Project76Profile.exe+816C5B8` |  |
| `fMaxAvoidanceRadius:Pathfinding` | Chemins des PNJ : rayon maximum d'esquive | 512 | `Project76Profile.exe+816BF28` |  |
| [[fMaxClosePointDistanceSearchCostScale\|fMaxClosePointDistanceSearchCostScale:Pathing]] | Chemins des PNJ, de près, points, distance, recherche : échelle maximum de prix | 4 | `Project76Profile.exe+8031390` |  |
| [[fMaxCollisionTime\|fMaxCollisionTime:Pathfinding]] | Chemins des PNJ : durée maximum des collisions | 1 | `Project76Profile.exe+816BBC0` |  |
| `fMaxCommandTravelShiftMult:Pathing` | Chemins des PNJ, ordres, voyage : multiplicateur de décalage maximum | 1.5 | `Project76Profile.exe+805E428` |  |
| [[fMaxDistanceFromNavmeshMult\|fMaxDistanceFromNavmeshMult:Pathfinding]] | Chemins des PNJ, distance : multiplicateur maximum des surfaces de déplacement | 0.25 | `Project76Profile.exe+816CDE8` |  |
| `fMaxDistanceToOpenDoor:Pathfinding` | Chemins des PNJ, ouverture, portes : distance maximum | 150 | `Project76Profile.exe+816C2C0` |  |
| `fMaxDistanceToPathToFurniture:Pathing` | Chemins des PNJ, chemins vers les meubles : distance maximum | 500 | `Project76Profile.exe+805E108` |  |
| [[fMaxDistFromPathRadiusMult\|fMaxDistFromPathRadiusMult:Pathfinding]] | Chemins des PNJ, distance : multiplicateur de rayon maximum depuis les chemins | 2 | `Project76Profile.exe+816B5B0` |  |
| [[fMaxEdgeLength\|fMaxEdgeLength:Pathfinding]] | Chemins des PNJ : longueur maximum du bord | 512 | `Project76Profile.exe+816B0D0` |  |
| [[fMaxFitnessMultiplier\|fMaxFitnessMultiplier:Pathfinding]] | Chemins des PNJ : multiplicateur maximum du niveau | 2 | `Project76Profile.exe+816B880` |  |
| `fMaximumDistanceOfAvoidNodesFromTrianglePathBounds:Pathfinding` | Chemins des PNJ, distance, esquive, points depuis les modèles 3D : limite maximum des chemins | 4096 | `Project76Profile.exe+8169F88` |  |
| `fMaximumDistanceOfAvoidNodesFromTrianglePathNodes:Pathfinding` | Chemins des PNJ, esquive, points depuis les modèles 3D : distance maximum | 0 | `Project76Profile.exe+8169FA8` |  |
| [[fMaxOffsetFromPathToIgnoreSqr\|fMaxOffsetFromPathToIgnoreSqr:Pathfinding]] | Chemins des PNJ, carré : décalage maximum depuis les chemins avant sans tenir compte | 400 | `Project76Profile.exe+816ABF0` |  |
| `fMaxPathDistanceForCompanionWarping:Pathfinding` | Chemins des PNJ, compagnons, voyage : distance maximum des chemins | 4000 | `Project76Profile.exe+80353C8` |  |
| [[fMaxPercentDesiredOrientationAngleToTween\|fMaxPercentDesiredOrientationAngleToTween:Pathfinding]] | Chemins des PNJ, transition douce : angle maximum de direction voulue, en pourcentage | 1 | `Project76Profile.exe+816AC10` |  |
| [[fMaxSpeedPercentageDifferenceToAttemptFootSync\|fMaxSpeedPercentageDifferenceToAttemptFootSync:Pathfinding]] | Chemins des PNJ, pas, synchronisation : écart de vitesse maximum avant essais, en pourcentage | 0.05 | `Project76Profile.exe+805C100` |  |
| `fMaxSpeedPercentageReachedToMakeNewPath:Pathfinding` | Chemins des PNJ, arrivée avant réalisation, chemins nouveaus : vitesse maximum, en pourcentage | 0.1 | `Project76Profile.exe+802DC28` |  |
| `fMaxTimeBlockedByActors:Pathfinding` | Chemins des PNJ, parade par les personnages : durée maximum | 1 | `Project76Profile.exe+816BF88` |  |
| [[fMaxTimeSizeAvoidNode\|fMaxTimeSizeAvoidNode:Pathfinding]] | Chemins des PNJ, esquive, points : taille maximum de durée | 1 | `Project76Profile.exe+816BEE8` |  |
| `fMaxTimeToStartMoving:Pathfinding` | Chemins des PNJ, déplacement : durée maximum avant début | 1 | `Project76Profile.exe+802DCC8` |  |
| `fMinAvoidanceRadius:Pathfinding` | Chemins des PNJ : rayon minimum d'esquive | 256 | `Project76Profile.exe+816BF08` |  |
| `fMinCollisionTime:Pathfinding` | Chemins des PNJ : durée minimum des collisions | 0.25 | `Project76Profile.exe+816BBA0` |  |
| `fMinDistToJog:Pathing` | Chemins des PNJ : distance minimum avant petite course | 1200 | `Project76Profile.exe+7FCDC48` |  |
| `fMinDistToRun:Pathing` | Chemins des PNJ : distance minimum avant course | 1400 | `Project76Profile.exe+7FCDC28` |  |
| `fMinDistToWalkFast:Pathing` | Chemins des PNJ : distance minimum rapide avant marche | 500 | `Project76Profile.exe+7FCDC68` |  |
| `fMinFailureDistance:Pathfinding` | Chemins des PNJ : distance minimum d'échec | 500 | `Project76Profile.exe+805FB38` |  |
| [[fMinimalUsePathingCost\|fMinimalUsePathingCost:Pathfinding]] | Chemins des PNJ, utilisation réduite : prix des chemins | 409600 | `Project76Profile.exe+816B1B8` |  |
| `fMinPathDistanceForCompanionWarping:Pathfinding` | Chemins des PNJ, compagnons, voyage : distance minimum des chemins | 2000 | `Project76Profile.exe+80353A8` |  |
| [[fMinStairSpeed\|fMinStairSpeed:Pathfinding]] | Chemins des PNJ : vitesse minimum des escaliers | 80 | `Project76Profile.exe+805F9D0` |  |
| `fMinTimeToStartMoving:Pathfinding` | Chemins des PNJ, déplacement : durée minimum avant début | 0.25 | `Project76Profile.exe+802DCA8` |  |
| [[fMovementBlockedTimer\|fMovementBlockedTimer:Pathfinding]] | Chemins des PNJ, déplacement : minuteur de parade | 0.005 | `Project76Profile.exe+805D3F0` |  |
| `fMovementNearTargetAvoidCost` | Déplacement, de près, cible : prix d'esquive | 25 | `Project76Profile.exe+800F3D0` | Peut-être |
| `fMovementNearTargetAvoidRadius` | Déplacement, de près, cible : rayon d'esquive | 64 | `Project76Profile.exe+800F3B0` | Peut-être |
| `fMovementTargetAvoidCost` | Déplacement, cible : prix d'esquive | 25 | `Project76Profile.exe+800F390` |  |
| `fMovementTargetAvoidRadius` | Déplacement, cible : rayon d'esquive | 512 | `Project76Profile.exe+800F370` |  |
| [[fMovementTargetAvoidRadiusMult]] | Déplacement, cible, esquive : multiplicateur de rayon | 1.25 | `Project76Profile.exe+800F350` |  |
| [[fNavmeshBoundsActorRadiusMultiplier\|fNavmeshBoundsActorRadiusMultiplier:Pathfinding]] | Chemins des PNJ, surfaces de déplacement, limite, personnages : multiplicateur de rayon | 1 | `Project76Profile.exe+816C1F8` |  |
| [[fNavmeshBoundsMinTimeOfImpact\|fNavmeshBoundsMinTimeOfImpact:Pathfinding]] | Chemins des PNJ, surfaces de déplacement, impact : durée minimum de limite | 0.0333 | `Project76Profile.exe+816C1D8` |  |
| [[fNodeDistanceThreshold\|fNodeDistanceThreshold:Pathfinding]] | Chemins des PNJ, points : seuil de distance | 25 | `Project76Profile.exe+8060448` |  |
| `fNormalizedSpeedForPlayerToPathToFurniture` | Vitesse de mise à l'échelle pour le joueur vers les chemins vers les meubles | 1.5 | `Project76Profile.exe+7FFE948` |  |
| [[fObstacleManagerMinHeight\|fObstacleManagerMinHeight:Pathfinding]] | Chemins des PNJ, obstacles : hauteur minimum de la gestion | 48 | `Project76Profile.exe+8030D50` |  |
| [[fObstacleManagerMinWidth\|fObstacleManagerMinWidth:Pathfinding]] | Chemins des PNJ, obstacles : largeur minimum de la gestion | 16 | `Project76Profile.exe+8030D70` |  |
| [[fObstacleUpdateDeltaWhenMoving\|fObstacleUpdateDeltaWhenMoving:Pathfinding]] | Chemins des PNJ, obstacles : écart de mise à jour pendant déplacement | 1 | `Project76Profile.exe+8030CF0` |  |
