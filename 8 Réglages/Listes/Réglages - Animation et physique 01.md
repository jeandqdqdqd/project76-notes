---
type: "liste"
---
# Réglages - Animation et physique 01

Retour : [[Réglages - Animation et physique]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `bAddBipedWhenKeyframed:HAVOK` | Physique, ajout. Option : le corps pendant « Keyframed » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD3EF8` |  |
| `bAllowAllNonActorGraphsOnServer:Animation` | Animation, dans tous les cas, ce qui n'est pas un personnage. Autorise : le graphe d'animation sur le serveur (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80330F0` | Oui |
| `bAllowCharacterBumper:HAVOK` | Physique, personnages. Autorise : « Bumper » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8101160` |  |
| `bAllowGraphDriven:Animation` | Animation, graphe d'animation. Autorise : « Driven » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805C680` |  |
| `bAllowQueuedEventsSent:Animation` | Animation, liste, événements. Autorise : envoi (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805D240` |  |
| `bAlwaysSaveAllInfo:Animation` | Animation, sauvegardes, dans tous les cas. Force : les données (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F4A68` |  |
| `bAnimateClothOnDead:Cloth` | Tissus, animations. Option : les tissus sur la mort (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805F518` |  |
| `bAnimateClothOnDown:Cloth` | Tissus, animations. Option : les tissus sur vers le bas (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805F4F8` |  |
| `bAnimateClothOnSitSleep:Cloth` | Tissus, animations, tissus sur assis. Option : sommeil (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805F4B8` |  |
| `bAnimateClothOnSwim:Cloth` | Tissus, animations. Option : les tissus sur nage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805F4D8` |  |
| `bAnimClothLOD:Cloth` | Tissus, animations. Option : détail au loin (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8100FC0` |  |
| `bAnimInterpEnable:Animation` | Animation, animations. Active : transition douce (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C620` |  |
| `bApplyFootSyncVelocityChange:Animation` | Animation, application, pas, synchronisation. Option : écart de vitesse (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8033030` |  |
| `bAssertOnBadMovementAngle:Animation` | Animation. Vérifie : angle sur déplacement moins bonne (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805C7A0` |  |
| `bBreakOnThreadingWarning:HAVOK` | Physique, usure et réparation sur les calculs en parallèle. Option : alerte (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8102C50` |  |
| `bConstantlySwitchClothLOD:Cloth` | Tissus, changement fixe. Option : détail au loin (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805F498` |  |
| `bDebugMultithreaded:HAVOK` | Physique. Teste : les calculs en parallèle (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8100E50` |  |
| `bDisableHavokAsserts:HAVOK` | Physique. Désactive : vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FF9950` |  |
| `bDisplayCharProxyManifold:HAVOK` | Physique, personnages, remplaçant. Affiche : « Manifold » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8101858` |  |
| `bDisplayFootIKDebug:Animation` | Animation, placement des pieds et des mains. Affiche : les tests (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8033180` |  |
| `bDrawAnimPoseInVDB:Animation` | Animation, animations. Affiche : la posture dans le débogueur visuel (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F4B08` |  |
| `bDrawCastResult:HAVOK` | Physique, lancement. Affiche : le résultat (1 = oui, 0 = non) | 0 | `Project76Profile.exe+81017B0` |  |
| `bDrawClothDeformedBones:Cloth` | Tissus, « Deformed ». Affiche : les os (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8100F80` |  |
| `bDrawParticleStepPositions:Cloth` | Tissus, particules. Affiche : position d'étape (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8100FA0` |  |
| `bDrawRagdollPoseInVDB:Animation` | Animation, ragdoll. Affiche : la posture dans le débogueur visuel (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F4B28` |  |
| `bDrawVDBClosestResults:CollisionQuery` | CollisionQuery, débogueur visuel, de près. Affiche : le résultat (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8101490` |  |
| `bDrawVDBContactResults:CollisionQuery` | CollisionQuery, débogueur visuel, contact. Affiche : le résultat (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8101470` |  |
| `bDrawVDBRaycastResults:CollisionQuery` | CollisionQuery, débogueur visuel, tests de ligne droite. Affiche : le résultat (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8101450` |  |
| `bDriveRagdollWithGraph:Animation` | Animation, disque. Option : les ragdolls avec le graphe d'animation (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F4AE8` |  |
| `bDumpSubgraphAnimations:Animation` | Animation, « Subgraph ». Note dans les journaux : les animations (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F4D88` |  |
| `bEnableContactCaching:HAVOK` | Physique, contact. Active : les données gardées (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8100E70` |  |
| `bEnableHighFrequencyHavokVDBCapture:Havok` | Physique, débogueur visuel, capture. Active : rythme haut (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8100E30` |  |
| `bEnablePrediction:Cloth` | Tissus. Active : prévision (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8100FE0` |  |
| `bEnableScaling:Cloth` | Tissus. Active : échelle (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8101000` |  |
| `bEnableThreadSafetyChecks:HAVOK` | Physique, calculs en parallèle. Active : vérification sûre (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8100E10` |  |
| `bFeedbackToGraphFromCharacterController:Animation` | Animation, retour vers le graphe d'animation depuis les personnages. Option : la manette (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C640` |  |
| `bFindContactPointsOnAdd:HAVOK` | Physique, recherche, contact. Option : points sur ajout (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8100DD0` |  |
| `bFootIK:Animation` | Animation. Option : le placement des pieds et des mains (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F4AA8` |  |
| `bFootIKFeedback:Animation` | Animation, placement des pieds et des mains. Option : retour (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8060FE8` |  |
| `bForceJumpingFromGraph:HAVOK` | Physique. Force : saut depuis le graphe d'animation (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805C320` |  |
| `bForceUseSimulatedAnimationGraph:Animation` | Animation, utilisation, simulation, animations. Force : le graphe d'animation (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80330D0` |  |
| `bHandIK:Animation` | Animation, mains. Option : le placement des pieds et des mains (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F4AC8` |  |
| `bHavokDebug:HAVOK` | Physique. Option : les tests (1 = oui, 0 = non) | 1 | `Project76Profile.exe+81013E0` |  |
| `bHumanoidFootIKEnable:Animation` | Animation, « Humanoid ». Active : le placement des pieds et des mains (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C660` |  |
| `bIgnoreNIFFlags:Animation` | Animation, modèles 3D. Ignore : les options (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F4C80` |  |
| `bInitVDB:HAVOK` | Physique, préparation. Option : le débogueur visuel (1 = oui, 0 = non) | 1 | `Project76Profile.exe+81013C0` |  |
| `bLoadLocalSetupData:Cloth` | Tissus, préparation local. Charge : les données (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8100F60` |  |
| `bMergeHavokShape:General` | Général, physique groupée. Option : la forme (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FE2DB0` |  |
| `bMinimized:Animation` | Animation : fenêtre réduite (1 = oui, 0 = non) | 1 | `Project76Profile.exe+803C538` |  |
| `bMinimized:CollisionMesh` | CollisionMesh : fenêtre réduite (1 = oui, 0 = non) | 1 | `Project76Profile.exe+803D198` |  |
| `bMinimized:VDB` | VDB : fenêtre réduite (1 = oui, 0 = non) | 1 | `Project76Profile.exe+803CBC8` |  |
| `bPreventHavokAddAll:HAVOK` | Physique, dans tous les cas. Empêche : ajout (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FE8C90` |  |
| `bPreventHavokAddClutter:HAVOK` | Physique, ajout. Empêche : les objets destructibles (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FE8C70` |  |
| `bRandomizeGraphSeed:Animation` | Animation, graphe d'animation. Option : « Seed » au hasard (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F4C40` |  |
| `bRefreshMovementAction:Animation` | Animation, déplacement. Met à jour : action (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8060D38` |  |
| `bRetryMovementActionOnlyOnRemoteActors:Animation` | Animation, essais, déplacement, action, uniquement sur de loin. Option : les personnages (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8060D58` |  |
| `bShowAnimEventOrder:Animation` | Animation, animations, événements. Affiche : ordre (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803A678` |  |
| `bshowDisabledAsserts:HAVOK` | Physique, « bshow », désactivation. Option : vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8101400` |  |
| `bShowPoseTransformWarnings:Animation` | Animation, posture, « Transform ». Affiche : alerte (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F4C60` |  |
| `bSimulateClothDisable:Cloth` | Tissus. Simule : désactivation (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805F538` |  |
| `bSkipAnimationTextExport:Animation` | Animation, animations, texte. Ignore : l'export (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD47F0` |  |
| `bTriggerLeaveOnTravelEvent:Havok` | Physique, déclenchement, sortie sur voyage. Option : les événements (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FF9CB0` |  |
| `bUseAnimationBoneLOD:Animation` | Animation, animations, os. Utilise : détail au loin (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C7C0` |  |
| `bUseAttachRefController:Animation` | Animation, liaison, objets placés. Utilise : la manette (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FD99B8` |  |
| `bUseCastFromOffset:Havok` | Physique. Utilise : lancement depuis décalage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+81275F0` |  |
| `bUseCharacterRB:HAVOK` | Physique, personnages. Utilise : « RB » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8101100` |  |
| `bUseContoursToControlSpeeds:Animation` | Animation. Utilise : vitesse des contours vers les commandes (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8060F00` |  |
| `bUseCustomCCShapes:Havok` | Physique, « CC » personnalisé. Utilise : la forme (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C0C0` |  |
| `bUseSimulatedAnimationGraph:Animation` | Animation, simulation, animations. Utilise : le graphe d'animation (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80330B0` |  |
| `bUseUnsupportedCast:HAVOK` | Physique, « Unsupported ». Utilise : lancement (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8127578` |  |
| `bUseVariableCache:Animation` | Animation, variable. Utilise : les données gardées (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F5000` |  |
| `bValidateStanceData:Animation` | Animation, posture. Vérifie : les données (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FF7B80` |  |
| `bVDBAlwaysAddWorld:Havok` | Physique, débogueur visuel, dans tous les cas, ajout. Option : le monde (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8101350` |  |
| [[fanimEventFadeTime\|fanimEventFadeTime:Animation]] | Animation, « fanim », événements : durée d'atténuation | 1 | `Project76Profile.exe+803A658` |  |
| [[fAnimInterpFarDist\|fAnimInterpFarDist:Animation]] | Animation, animations, transition douce : distance de loin | 1800 | `Project76Profile.exe+80F4E78` |  |
| `fAnimInterpInvisibleAndFarTime:Animation` | Animation, animations, transition douce : durée de l'invisibilité et de loin | 0.5 | `Project76Profile.exe+80F4E38` |  |
| `fAnimInterpMaxTime:Animation` | Animation, animations : durée maximum de transition douce | 0.17 | `Project76Profile.exe+80F4E18` |  |
| `fAnimInterpMinTime:Animation` | Animation, animations : durée minimum de transition douce | 0.04 | `Project76Profile.exe+80F4DF8` |  |
| [[fAnimInterpNearDist\|fAnimInterpNearDist:Animation]] | Animation, animations, transition douce : distance de près | 1200 | `Project76Profile.exe+80F4E58` |  |
| [[fAnimInterpSlop\|fAnimInterpSlop:Animation]] | Animation, animations : marge d'erreur de transition douce | 0.25 | `Project76Profile.exe+80F4A88` |  |
| [[fApproximateDistanceToWalkSpeedFromStanding\|fApproximateDistanceToWalkSpeedFromStanding:Animation]] | Animation, vitesse de marche depuis debout : distance approchée | 25 | `Project76Profile.exe+805D450` |  |
| `fBipedTiltMult:HAVOK` | Physique, corps : multiplicateur de pente | 0.85 | `Project76Profile.exe+8101140` |  |
| [[fBoneLODDistanceScale\|fBoneLODDistanceScale:Animation]] | Animation, os, détail au loin : échelle de distance | 1 | `Project76Profile.exe+80F4DD8` |  |
| [[fBoneLODDistanceScaleSlope\|fBoneLODDistanceScaleSlope:Animation]] | Animation, os, détail au loin, distance : pente d'échelle | 0.01 | `Project76Profile.exe+80F4F58` |  |
| `fBoneLODMaxDistanceScale:Animation` | Animation, os, détail au loin : échelle maximum de distance | 1.5 | `Project76Profile.exe+80F4F78` |  |
| [[fCameraCasterFadeSittingRadius\|fCameraCasterFadeSittingRadius:HAVOK]] | Physique, caméra, lancement, atténuation : rayon assis | 45 | `Project76Profile.exe+8033270` |  |
| `fCharacterMaxSlope:HAVOK` | Physique : pente maximum des personnages | 60 | `Project76Profile.exe+8101180` |  |
| `fCharControllerWarpDistSqr:HAVOK` | Physique, personnages, manette, carré : distance de voyage | 6000000.0 | `Project76Profile.exe+81010E0` |  |
| `fCharConWarpZSeparation:HAVOK` | Physique, personnages, « Con » : espace de voyage, axe Z | 135 | `Project76Profile.exe+805C830` |  |
| `fClothLODDistanceSqr:Cloth` | Tissus, carré : distance de détail au loin | 5000000.0 | `Project76Profile.exe+805F578` |  |
| `fClothTimingBudget:Cloth` | Tissus : budget de durée | 0.01 | `Project76Profile.exe+805F598` |  |
| [[fControllerIronSightMult\|fControllerIronSightMult:Animation]] | Animation, manette : multiplicateur de visée dans le viseur | 0.45 | `Project76Profile.exe+8060CD8` |  |
| `fControllerXMax:Animation` | Animation : la manette maximum, axe X | 0.5 | `Project76Profile.exe+8060C58` |  |
| [[fControllerXOffset\|fControllerXOffset:Animation]] | Animation : décalage de la manette, axe X | 0.5 | `Project76Profile.exe+8060CF8` |  |
| `fControllerXSpeed:Animation` | Animation : vitesse de la manette, axe X | 0.9 | `Project76Profile.exe+8060C98` |  |
| `fControllerYMax:Animation` | Animation : la manette maximum, axe Y | 0.5 | `Project76Profile.exe+8060C78` |  |
| [[fControllerYOffset\|fControllerYOffset:Animation]] | Animation : décalage de la manette, axe Y | 0.5 | `Project76Profile.exe+8060D18` |  |
| [[fControllerYSpeed\|fControllerYSpeed:Animation]] | Animation : vitesse de la manette, axe Y | 1 | `Project76Profile.exe+8060CB8` |  |
| `fCreatedScrapplePhysicsRadius:Havok` | Physique, création, « Scrapple » : rayon de la physique | 64 | `Project76Profile.exe+7FDF898` |  |
| `fDefaultSpeedBlendOutTimeSC:Animation` | Animation, vitesse, transition, « SC » : durée par défaut en sortie | 1.5 | `Project76Profile.exe+8060B38` |  |
| [[fDefaultSpeedDeltaSmoothedMaxAccelerationSC\|fDefaultSpeedDeltaSmoothedMaxAccelerationSC:Animation]] | Animation, vitesse, écart, « SC » : accélération par défaut maximum d'adoucissement | 5 | `Project76Profile.exe+8060B18` |  |
| [[fDefaultSpeedDeltaSmoothedMaxSpeedSC\|fDefaultSpeedDeltaSmoothedMaxSpeedSC:Animation]] | Animation, vitesse, « SC » : adoucissement par défaut maximum d'écart | 150 | `Project76Profile.exe+8060AF8` |  |
| [[fDefaultWaterfallCurrentVelocity\|fDefaultWaterfallCurrentVelocity:HAVOK]] | Physique : vitesse par défaut en cours de la cascade | 6 | `Project76Profile.exe+7FE8CB0` |  |
| `fDirectionSmoothedAcceleration:Animation` | Animation, direction : accélération d'adoucissement | 2 | `Project76Profile.exe+8060C38` |  |
| `fDirectionSmoothedMaxSpeed:Animation` | Animation, direction : vitesse maximum d'adoucissement | 0.25 | `Project76Profile.exe+8060C18` |  |
| [[fExpeditedAnimationTimeout\|fExpeditedAnimationTimeout:Animation]] | Animation, « Expedited » : délai avant abandon des animations | 3 | `Project76Profile.exe+805D4B0` |  |
| `fEyeAnimDownMaxTexCoordOffset` | Yeux, animations, vers le bas, textures : décalage maximum de position | -0.1 | `Project76Profile.exe+802BA70` |  |
| `fEyeAnimLeftRightMaxTexCoordOffset` | Yeux, animations, à gauche, à droite, textures : décalage maximum de position | 0.4 | `Project76Profile.exe+802BA90` |  |
| `fEyeAnimUpMaxTexCoordOffset` | Yeux, animations, vers le haut, textures : décalage maximum de position | 0.01 | `Project76Profile.exe+802BA50` |  |
| [[fFaceAnimCutOffDist\|fFaceAnimCutOffDist:Animation]] | Animation, visage, animations : distance de coupure | 500 | `Project76Profile.exe+80F4E98` |  |
| [[fFaceAnimCutoffDistFloor\|fFaceAnimCutoffDistFloor:Animation]] | Animation, visage, animations, sol : distance de coupure | 250 | `Project76Profile.exe+80F4EB8` |  |
| [[fFaceAnimDistanceScaleSlope\|fFaceAnimDistanceScaleSlope:Animation]] | Animation, visage, animations, distance : pente d'échelle | 10 | `Project76Profile.exe+80F4ED8` |  |
| [[fFadeInAllowanceForUnposedRagdolls\|fFadeInAllowanceForUnposedRagdolls:Havok]] | Physique, ragdolls : marge d'apparition progressive pour « Unposed » | 5 | `Project76Profile.exe+805D4F0` |  |
| [[fFloatingObjectBobbingForceMultiplier\|fFloatingObjectBobbingForceMultiplier:Havok]] | Physique, flottement, objets, balancement : multiplicateur de force | 0.1 | `Project76Profile.exe+8032348` |  |
| [[fFloatingObjectClampOffsetForceDistanceFromCenter\|fFloatingObjectClampOffsetForceDistanceFromCenter:Havok]] | Physique, flottement, objets, limite, décalage, du centre : distance de force | 0.1 | `Project76Profile.exe+8032308` |  |
| [[fFloatingObjectFlattenedPrecisionMod\|fFloatingObjectFlattenedPrecisionMod:Havok]] | Physique, flottement, objets, à plat : correction de précision | 0.01 | `Project76Profile.exe+80322E8` |  |
| [[fFloatingObjectStartBobAtSubmergedPercent\|fFloatingObjectStartBobAtSubmergedPercent:Havok]] | Physique, flottement, objets, début : balancement sur l'eau, en pourcentage | 0.25 | `Project76Profile.exe+8032328` |  |
| [[fFurnitureAnimationStartTimeout\|fFurnitureAnimationStartTimeout:Animation]] | Animation, meubles, animations : délai avant abandon de début | 10 | `Project76Profile.exe+805D470` |  |
| [[fFurnitureAnimationTimeout\|fFurnitureAnimationTimeout:Animation]] | Animation, meubles : délai avant abandon des animations | 24 | `Project76Profile.exe+805D490` |  |
| [[fFurnitureWalkingEntryMinAcceptableDistanceSq\|fFurnitureWalkingEntryMinAcceptableDistanceSq:Animation]] | Animation, meubles, marche, « Sq » : distance permise minimum d'entrée | 60 | `Project76Profile.exe+805D430` |  |
| [[fGameplayImpulseMinMass]] | Jeu : masse minimum de poussée | 5 | `Project76Profile.exe+8019510` |  |
| `fGameplayImpulseMultBiped` | Jeu, corps : multiplicateur de poussée | 0.6 | `Project76Profile.exe+80194B0` |  |
| `fGameplayImpulseMultClutter` | Jeu, objets destructibles : multiplicateur de poussée | 1 | `Project76Profile.exe+80194F0` |  |
| `fGameplayImpulseMultDebrisLarge` | Jeu, objets destructibles : multiplicateur grand de poussée | 1 | `Project76Profile.exe+8019530` |  |
| `fGameplayImpulseMultProp` | Jeu, objets : multiplicateur de poussée | 1 | `Project76Profile.exe+80194D0` |  |
| `fGameplayImpulseMultTrap` | Jeu, mines et pièges : multiplicateur de poussée | 1 | `Project76Profile.exe+8019490` |  |
| [[fGameplayImpulseScale]] | Jeu : échelle de poussée | 5 | `Project76Profile.exe+8019470` |  |
| `fGoodPosCastCheckDepth:HAVOK` | Physique, morale, position, lancement : profondeur de vérification | 0.1 | `Project76Profile.exe+81011C0` |  |
| `fGoodPosCheckDepth:HAVOK` | Physique, morale, position : profondeur de vérification | 0.1 | `Project76Profile.exe+81011A0` |  |
| `fHavokTauRatio` | Physique : coefficient de « Tau » | 0.5 | `Project76Profile.exe+805A820` |  |
| [[fHavokWindMultiplier\|fHavokWindMultiplier:HAVOK]] | Physique : multiplicateur du vent | 1500 | `Project76Profile.exe+8100DF0` |  |
| [[fHazardLightFadeoutSpeed\|fHazardLightFadeoutSpeed:Animation]] | Animation, zones dangereuses, lumière : vitesse d'atténuation | 40 | `Project76Profile.exe+8061280` |  |
| `fImpulseLimit:RagdollAnim` | RagdollAnim : limite de poussée | 15 | `Project76Profile.exe+81017F8` |  |
| [[fInterpLODDistanceScaleSlope\|fInterpLODDistanceScaleSlope:Animation]] | Animation, transition douce, détail au loin, distance : pente d'échelle | 0.045 | `Project76Profile.exe+80F4F18` |  |
| `fInterpLODMaxDistanceScale:Animation` | Animation, transition douce, détail au loin : échelle maximum de distance | 4 | `Project76Profile.exe+80F4F38` |  |
| [[fKnockdownAgilBase]] | Chute sur un coup : valeur fixe ajoutée au diviseur de la chance | 0 | `Project76Profile.exe+80128B0` |  |
| [[fKnockdownAgilMult]] | Chute sur un coup : divise la chance (l'Agilité est remplacée par 50 pour tout le monde) | 1 | `Project76Profile.exe+80128D0` |  |
| [[fKnockdownChance]] | Chute sur un coup : chance maximum (0,25 = 25 %) | 0.25 | `Project76Profile.exe+8012930` |  |
| `fKnockdownTargetMagnitude:Gameplay` | Jeu, déséquilibre : intensité de la cible | 100 | `Project76Profile.exe+8060E68` |  |
| `fMaxFrameCounterDifferenceToConsiderVisible:Animation` | Animation, images, visibilité : écart maximum du compteur avant prise en compte | 0.066667 | `Project76Profile.exe+805C720` |  |
| `fMaxPickTime:HAVOK` | Physique : durée maximum de choix | 0.003 | `Project76Profile.exe+7FD3F18` |  |
| `fMaxPickTimeDebug:HAVOK` | Physique, tests : durée maximum de choix | 0.06 | `Project76Profile.exe+7FD3F38` |  |
| `fMaxRandomDelay:HAVOK` | Physique : délai maximum au hasard | -1 | `Project76Profile.exe+8100EE8` |  |
| `fMaxRootAngleBeforeTeleport:Cloth` | Tissus : angle maximum de l'élément parent avant voyage | 0.392699 | `Project76Profile.exe+8101040` |  |
| `fMaxRootDistanceBeforeTeleport:Cloth` | Tissus : distance maximum de l'élément parent avant voyage | 50 | `Project76Profile.exe+8101020` |  |
| `fMaxSpeedAdjustmentPercent:Animation` | Animation : correction de vitesse maximum, en pourcentage | 2 | `Project76Profile.exe+80F4D10` |  |
| `fMaxVelocityAdjustPercent:Animation` | Animation : correction de vitesse maximum, en pourcentage | 0.3 | `Project76Profile.exe+8033050` |  |
| `fMaxWindActionTimingDifference:HAVOK` | Physique, vent, action : écart de durée maximum | 0.8 | `Project76Profile.exe+8100EC8` |  |
| [[fMissileIgnoreNearCollisionDist]] | Projectiles, sans tenir compte, de près : distance des collisions | 300 | `Project76Profile.exe+8012C70` |  |
| [[fMotionFeedbackMinAngleDelta\|fMotionFeedbackMinAngleDelta:Animation]] | Animation, déplacement, retour : écart d'angle minimum | 20 | `Project76Profile.exe+805D1E0` |  |
| `fMotionFeedbackMinSpeed:Animation` | Animation, déplacement : vitesse minimum de retour | 5 | `Project76Profile.exe+805D200` |  |
| [[fMotionFeedbackMinSpeedDelta\|fMotionFeedbackMinSpeedDelta:Animation]] | Animation, déplacement, retour : écart de vitesse minimum | 25 | `Project76Profile.exe+805D1C0` |  |
| [[fMotionFeedbackMinTime\|fMotionFeedbackMinTime:Animation]] | Animation, déplacement : durée minimum de retour | 0.5 | `Project76Profile.exe+805D220` |  |
| [[fMountDismountTimeout\|fMountDismountTimeout:Animation]] | Animation, monture (reste de Skyrim) : délai avant abandon de la monture | 8 | `Project76Profile.exe+805D410` |  |
| `fMoveLimitMass:HAVOK` | Physique, déplacement : masse de limite | 95 | `Project76Profile.exe+7FD3ED8` |  |
| [[fPlayerCharacterDrawSheatheTimeout\|fPlayerCharacterDrawSheatheTimeout:Animation]] | Animation, joueur, personnages, rendu : délai avant abandon d'arme rangée | 3 | `Project76Profile.exe+805DC48` |  |
| `fPlayerFirstSpeedBlendOutTime:Animation` | Animation, joueur, premier, vitesse, transition : durée en sortie | 0.25 | `Project76Profile.exe+8060BF8` |  |
| `fPlayerFirstSpeedDeltaSmoothedMaxAcceleration:Animation` | Animation, joueur, premier, vitesse, écart : accélération maximum d'adoucissement | 10 | `Project76Profile.exe+8060BD8` |  |
| `fPlayerFirstSpeedDeltaSmoothedMaxSpeed:Animation` | Animation, joueur, premier, vitesse : adoucissement maximum d'écart | 1000 | `Project76Profile.exe+8060BB8` |  |
| [[fQuadrupedTiltMult\|fQuadrupedTiltMult:HAVOK]] | Physique, « Quadruped » : multiplicateur de pente | 5.7 | `Project76Profile.exe+8101120` |  |
| `fRotationSpeedBlendOutTime:Animation` | Animation, rotation, vitesse, transition : durée en sortie | 0.1 | `Project76Profile.exe+8060B98` |  |
| `fRotationSpeedDeltaSmoothedMaxAcceleration:Animation` | Animation, rotation, vitesse, écart : accélération maximum d'adoucissement | 720 | `Project76Profile.exe+8060B78` |  |
| `fRotationSpeedDeltaSmoothedMaxSpeed:Animation` | Animation, rotation, vitesse : adoucissement maximum d'écart | 1440 | `Project76Profile.exe+8060B58` |  |
| `fSameBinAdjustment:Animation` | Animation : correction de « Bin » identique | 0.1 | `Project76Profile.exe+80F4CE8` |  |
| `fSecondsToBlendOut1stPersonRotationOffset` | En sortie, statistiques, personnages : décalage de rotation avant transition (n° 1), en secondes | 0.6 | `Project76Profile.exe+805E288` |  |
| `fSpecialIdlePickTime:Animation` | Animation, animations d'attente spécials : durée de choix | 250 | `Project76Profile.exe+805D300` |  |
| [[fStaggerCooldownDuration]] | Déséquilibre : durée de temps de repos | 4 | `Project76Profile.exe+8012430` |  |
| `fStaggerDaggerAR` | Déséquilibre, armes blanches : « AR » | 5 | `Project76Profile.exe+7FE5DA8` |  |
| [[fStaggerMaxDuration]] | Déséquilibre : durée maximum | 3 | `Project76Profile.exe+8012410` |  |
| [[fStepHeightModifier\|fStepHeightModifier:HAVOK]] | Physique, étape : correction de hauteur | 0.5 | `Project76Profile.exe+81011E0` |  |
| `fTrapHitEventDelayMS:Havok` | Physique, mines et pièges, impact : délai des événements, en millisecondes | 500 | `Project76Profile.exe+7FF9C70` |  |
| [[fTriggerEventDelayMS\|fTriggerEventDelayMS:Havok]] | Physique, déclenchement : délai des événements, en millisecondes | 500 | `Project76Profile.exe+7FF9C90` |  |
| `fTryTalkAnimationTimer` | Essais, parole : minuteur des animations | 3 | `Project76Profile.exe+8019CF0` |  |
| [[fUnsupportCastLength\|fUnsupportCastLength:HAVOK]] | Physique, « Unsupport » : longueur de lancement | 1 | `Project76Profile.exe+81275B8` |  |
| `fUnsupportedGravMult:HAVOK` | Physique, « Unsupported » : multiplicateur de la gravité | 4 | `Project76Profile.exe+8127598` |  |
| `fVegetationCollisionPAMultiplier:General` | Général, végétation, collisions : multiplicateur de l'armure assistée | 0.5 | `Project76Profile.exe+804E388` |  |
| `fVegetationCollisionRunningAttenuation:General` | Général, végétation, collisions : atténuation de course | 0.2 | `Project76Profile.exe+804E368` |  |
| `fWaterGravityFactor:Havok` | Physique, eau : coefficient de la trajectoire | 0.1 | `Project76Profile.exe+8032368` |  |
| `iExteriorBodyBufferSize:Havok` | Physique, en extérieur, corps : taille de réserve | 20480 | `Project76Profile.exe+7FE8420` |  |
| `iInteriorBodyBufferSize:Havok` | Physique, en intérieur, corps : taille de réserve | 7168 | `Project76Profile.exe+7FE8440` |  |
| [[iLoadIndexForAdaptiveLOD\|iLoadIndexForAdaptiveLOD:Animation]] | Animation : numéro de chargement pour détail au loin dynamique | 15 | `Project76Profile.exe+80F4EF8` |  |
| `iMaxAnimatedRefDelayFrames:Animation` | Animation, animations, images : délai maximum des objets placés | 1 | `Project76Profile.exe+7FE8480` |  |
| `iMaxAnimatedRefPhysicsDelayFrames:Animation` | Animation, animations, objets placés, images : délai maximum de la physique | 1 | `Project76Profile.exe+7FE84A0` |  |
| `iMaxViewCasterPicksHavok` | Regard, lancement, choix : la physique maximum | 10 | `Project76Profile.exe+8037D10` |  |
| `iMinAnimatedRefDelayFrames:Animation` | Animation, animations, images : délai minimum des objets placés | 1 | `Project76Profile.exe+7FE8460` |  |
| `iMinBonesForForceMinimalBoneUpdate:Animation` | Animation, os pour force, os réduite : mise à jour minimum | 3 | `Project76Profile.exe+805C780` |  |
| `iMinBonesToGenerateWhileSitting:Animation` | Animation : les os avant création pendant assis minimum | 5 | `Project76Profile.exe+805C760` |  |
| `iNumCellWorldExtents:Havok` | Physique, nombre, cellules (zones du monde) : étendue du monde | 256 | `Project76Profile.exe+7FE8400` |  |
| `iPlayerCharacterImagespaceModifierAnimCount:Animation` | Animation, joueur, personnages, image, correction : nombre des animations | 2 | `Project76Profile.exe+805DC28` |  |
| `iStaggerAttackChance` | Déséquilibre : chance d'attaque | 100 | `Project76Profile.exe+8011350` |  |
| [[iStaggerBlockOffset]] | Déséquilibre : décalage de parade | 2 | `Project76Profile.exe+8011370` |  |
| `iTryTalkAnimationAmount` | Essais, parole : nombre des animations | 5 | `Project76Profile.exe+8019D10` |  |
| `iVDBListenPortForNonServer:HAVOK` | Physique, débogueur visuel, écoute : l'adresse réseau sans le serveur | 25003 | `Project76Profile.exe+81013A0` |  |
| `iVDBListenPortForServer:HAVOK` | Physique, débogueur visuel, écoute : l'adresse réseau pour le serveur | 25001 | `Project76Profile.exe+8101380` | Oui |
| `iX:Animation` | Animation : valeur, axe X | -1 | `Project76Profile.exe+803C4F8` |  |
| `iX:CollisionMesh` | CollisionMesh : valeur, axe X | 90 | `Project76Profile.exe+803C620` |  |
| `iX:CollisionMesh` | CollisionMesh : valeur, axe X | 90 | `Project76Profile.exe+803D158` |  |
| `iX:VDB` | VDB : valeur, axe X | -1 | `Project76Profile.exe+803CB88` |  |
| `iY:Animation` | Animation : valeur, axe Y | 30 | `Project76Profile.exe+803C518` |  |
| `iY:CollisionMesh` | CollisionMesh : valeur, axe Y | 30 | `Project76Profile.exe+803C640` |  |
