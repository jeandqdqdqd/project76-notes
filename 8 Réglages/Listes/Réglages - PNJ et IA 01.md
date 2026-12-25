---
type: "liste"
---
# Réglages - PNJ et IA 01

Retour : [[Réglages - PNJ et IA]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `bAllowInvisibleActorAssertInDevBuild:General` | Général, invisibilité, personnages, vérification dans l'éditeur. Autorise : construction (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804ED50` | Peut-être |
| `bCombineActorGeometry:Actor` | Personnages, regroupement. Option : les modèles 3D (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8173980` |  |
| `bDeathDecayCorpse` | Mort, corps. Option : atténuation (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80180B0` | Peut-être |
| `bDisableHeadTracking:HeadTracking` | Regard des personnages, tête. Désactive : suivi (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805C500` |  |
| `bDisableNewActor:Actor` | Personnages. Désactive : les personnages nouveaus (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805C240` |  |
| `bEnableActorBehaviorComponentLogging:General` | Général, personnages, comportement, composants. Active : le journal technique (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804EA70` |  |
| `bEnableCompanionUI` | Compagnons. Active : l'interface (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8060260` |  |
| `bEnableDebugCombatDataActors:Actor` | Personnages, tests, en combat, données. Active : les personnages (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C2C0` |  |
| `bEnableDebugInvisibleActors:Actor` | Personnages, tests, invisibilité. Active : les personnages (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805C2E0` |  |
| `bEnableOnScreenDebugString:Actor` | Personnages, tests. Active : le texte sur l'écran (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805C280` |  |
| `bEndOfPathTracksTargetWhenTargetNotFollowingPath:AI` | IA, fin, chemins, suivi. Option : la cible pendant la cible sans suivi (1 = oui, 0 = non) | 0 | `Project76Profile.exe+802DC08` |  |
| `bExcludeDeadActorsDebugString:Actor` | Personnages, sans tenir compte, mort, tests. Option : le texte (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805C2A0` |  |
| `bFixAIPackagesOnLoad:General` | Général, usure et réparation, PNJ. Option : les lots sur chargement (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD4E60` |  |
| `bLeveledActorEasyCalcAllBelow` | Personnages, calcul facile, dans tous les cas. Option : niveau (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD35D8` |  |
| `bLogActorCustomizationDataOnApply:General` | Général, personnages. Note dans les journaux : les données personnalisés sur application (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FF7798` |  |
| `bMinimized:Actors` | Personnages : fenêtre réduite (1 = oui, 0 = non) | 1 | `Project76Profile.exe+803CEE0` |  |
| `bNPCSpawnManagerInvalidateTooCloseToPlayers:Spawning` | Spawning, PNJ, apparition, gestion, refus. Option : trop près vers le joueur (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FFEE28` |  |
| `bPlayerRespawnAddCustomMarkerToCorpse` | Joueur, réapparition, ajout. Option : les repères personnalisés vers les corps (1 = oui, 0 = non) | 0 | `Project76Profile.exe+801A370` | Peut-être |
| `bSandboxActorRadiusValidation:AI` | IA, vie libre des PNJ, vérification. Option : rayon des personnages (1 = oui, 0 = non) | 1 | `Project76Profile.exe+802E8E8` |  |
| `bSandboxActorRadiusValidation:AI` | IA, vie libre des PNJ, vérification. Option : rayon des personnages (1 = oui, 0 = non) | 0 | `Project76Profile.exe+802E928` |  |
| `bSandboxIdleMarkersDebug:AI` | IA, vie libre des PNJ, animations d'attente, repères. Option : les tests (1 = oui, 0 = non) | 1 | `Project76Profile.exe+802E968` |  |
| `bSandboxSmoothPathDebug:AI` | IA, vie libre des PNJ, chemins, tests. Option : adoucissement (1 = oui, 0 = non) | 0 | `Project76Profile.exe+802E948` |  |
| `bSandboxTraversalFlagsValidation:AI` | IA, vie libre des PNJ, « Traversal », options. Option : vérification (1 = oui, 0 = non) | 1 | `Project76Profile.exe+802E908` |  |
| `bSearchHardDriveForTexture:MainRender` | MainRender, recherche. Option : le disque strict pour les textures (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804E008` |  |
| `bShowFurnitureEntryMarkers:AI` | IA, meubles, entrée. Affiche : les repères (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FE3668` |  |
| `bShowFurnitureExitMarkers:AI` | IA, meubles, sortie. Affiche : les repères (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FE3688` |  |
| `bUseNavMeshForMovement:Actor` | Personnages. Utilise : les surfaces de déplacement pour déplacement (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C850` |  |
| `bUseTargetNotFollowingPathBehavior:AI` | IA, cible sans suivi, chemins. Utilise : le comportement (1 = oui, 0 = non) | 1 | `Project76Profile.exe+802DBE8` |  |
| [[fActorAlertSoundTimer]] | Personnages, alerte : minuteur des sons | 2 | `Project76Profile.exe+7FFB268` |  |
| `fActorAlphaFadeSeconds` | Personnages : atténuation d'opacité, en secondes | 1 | `Project76Profile.exe+7FFBB08` |  |
| `fActorAnimZAdjust` | Personnages : correction des animations, axe Z | 1.8 | `Project76Profile.exe+8019150` | Peut-être |
| [[fActorDefaultTurningSpeed]] | Personnages : vitesse par défaut de virage | 6.2832 | `Project76Profile.exe+7FFD888` |  |
| [[fActorLeaveWaterBreathTimer]] | Personnages, sortie, eau : minuteur de la respiration | 4 | `Project76Profile.exe+8017C50` |  |
| `fActorLookingHeightMult` | Personnages, regard : multiplicateur de hauteur | 0.75 | `Project76Profile.exe+7FFED08` |  |
| `fActorLuckSkillMult` | Personnages, chance : multiplicateur des compétences | 0.4 | `Project76Profile.exe+8017590` | Peut-être |
| `fActorStrengthEncumbranceMult` | Personnages, force : multiplicateur de la charge portée | 5 | `Project76Profile.exe+8017BF0` | Peut-être |
| `fActorSwimBreathTime` | Personnages : durée de la respiration | 35 | `Project76Profile.exe+8017C10` |  |
| [[fActorTeleportFadeSeconds]] | Personnages : atténuation de voyage, en secondes | 0.6667 | `Project76Profile.exe+7FFBAC8` |  |
| `fAiAcquireKillBase` | PNJ, acquisition : mise à mort de base | 50 | `Project76Profile.exe+7FFC508` | Peut-être |
| `fAiAcquireKillMult` | PNJ, acquisition : multiplicateur de mise à mort | -1 | `Project76Profile.exe+7FFC528` | Peut-être |
| `fAIAcquireObjectDistance` | PNJ, ramassage d'un objet : distance | 4000 | `Project76Profile.exe+7FFC608` |  |
| `fAiAcquirePickBase` | PNJ, acquisition : choix de base | 0 | `Project76Profile.exe+7FFC4C8` | Peut-être |
| `fAiAcquirePickMult` | PNJ, acquisition : multiplicateur de choix | -1 | `Project76Profile.exe+7FFC4E8` | Peut-être |
| [[fAIActivateHeight]] | PNJ : hauteur d'activation | 200 | `Project76Profile.exe+7FFC7C8` |  |
| [[fAIActivateReach]] | PNJ, activation : portée du bras | 300 | `Project76Profile.exe+7FFC7A8` |  |
| `fAIActorPackTargetHeadTrackMod` | PNJ, personnages, lots, cible : correction du regard qui suit une cible | 2 | `Project76Profile.exe+7FFD0E8` |  |
| `fAIAimBlockedHalfCircleRadius` | PNJ, visée, parade : rayon de cercle à moitié | 250 | `Project76Profile.exe+7FFDD08` |  |
| `fAIAimBlockedToleranceDegrees` | PNJ, visée : marge d'erreur de parade, en degrés | 10 | `Project76Profile.exe+7FFDCE8` |  |
| [[fAIAwareofPlayerTimer]] | PNJ, « Awareof » : minuteur du joueur | 5 | `Project76Profile.exe+7FFD608` |  |
| [[fAIBestHeadTrackDistance]] | PNJ, regard qui suit une cible meilleur : distance | 500 | `Project76Profile.exe+7FFD068` |  |
| `fAIButtonDelayOnInterrupt` | PNJ : délai des touches sur interruption | 0.25 | `Project76Profile.exe+7FFD7C8` | Peut-être |
| `fAICallCommandDistance` | PNJ, appels : distance des ordres | 1500 | `Project76Profile.exe+7FFC128` | Peut-être |
| `fAICanInterruptGreetingTimer` | PNJ, autorisation, interruption : minuteur de salutation | 2 | `Project76Profile.exe+7FFD808` | Peut-être |
| `fAICombatFleeScoreThreshold` | PNJ, en combat, fuite : seuil de note | 10 | `Project76Profile.exe+8010F10` | Peut-être |
| `fAICombatNoAreaEffectAllyDistance` | PNJ, en combat sans la zone, effets : distance des alliés | 350 | `Project76Profile.exe+8011BD0` | Peut-être |
| `fAICombatNoTargetLOSPriorityMult` | PNJ, en combat sans la cible, ligne de vue : multiplicateur de priorité | 1 | `Project76Profile.exe+8011930` | Peut-être |
| `fAICombatSlopeDifference` | PNJ, en combat : écart de pente | 48 | `Project76Profile.exe+8011D10` | Peut-être |
| `fAICombatTargetUnreachablePriorityMult` | PNJ, en combat, cible, hors d'atteinte : multiplicateur de priorité | 0.25 | `Project76Profile.exe+8011BF0` | Peut-être |
| `fAICombatUnreachableTargetPriorityMult` | PNJ, en combat, hors d'atteinte, cible : multiplicateur de priorité | 0.9 | `Project76Profile.exe+8011910` | Peut-être |
| `fAICommentTimeWindow` | PNJ, fenêtre : durée des commentaires | 1 | `Project76Profile.exe+7FFC9C8` |  |
| `fAICommentWaitingForPlayerInput` | PNJ, joueur, touches : attente des commentaires | 20 | `Project76Profile.exe+7FFD668` |  |
| `fAIDistanceRadiusForceToMinLocation` | PNJ, distance : force minimum de rayon vers le lieu | 25 | `Project76Profile.exe+7FFD568` |  |
| [[fAIDistanceRadiusMinLocation]] | PNJ, lieu : rayon minimum de distance | 100 | `Project76Profile.exe+7FFD548` |  |
| `fAIDodgeDecisionBase` | PNJ, esquive : décision de base | 10 | `Project76Profile.exe+800EDD0` | Peut-être |
| `fAIDodgeVerticalRangedAttackMult` | PNJ, esquive, à la verticale, à distance : multiplicateur d'attaque | 0.1 | `Project76Profile.exe+800EE10` | Peut-être |
| `fAIDodgeWalkChance` | PNJ, esquive : chance de marche | 75 | `Project76Profile.exe+800EDF0` | Peut-être |
| `fAIEnergyLevelBase` | PNJ : niveau de base de l'énergie | 0 | `Project76Profile.exe+7FFCAC8` |  |
| `fAIEngergyLevelMult` | PNJ, énergie : multiplicateur de niveau | 1 | `Project76Profile.exe+7FFCAE8` |  |
| [[fAIEscortDefaultWaitDistance]] | PNJ, escorte : distance par défaut d'attente | 256 | `Project76Profile.exe+7FFCF68` |  |
| [[fAIEscortHysteresisWidth]] | PNJ, escorte : largeur de marge avant de changer d'avis | 50 | `Project76Profile.exe+7FFCF88` |  |
| [[fAIEscortStartStopDelayTime]] | PNJ, escorte, début, fin : durée de délai | 1 | `Project76Profile.exe+7FFCFA8` |  |
| `fAIExclusiveGreetingTimer` | PNJ, « Exclusive » : minuteur de salutation | 2.5 | `Project76Profile.exe+7FFD1C8` | Peut-être |
| `fAIFaceTargetAnimationAngle` | PNJ, visage, cible : angle des animations | 35 | `Project76Profile.exe+800EE50` | Peut-être |
| `fAIFindBedChairsDistance` | PNJ, recherche, sommeil : distance assis | 8000 | `Project76Profile.exe+7FFC628` |  |
| `fAIFleeConfBase` | PNJ, fuite : les réglages de base | 40 | `Project76Profile.exe+800ED30` | Peut-être |
| `fAIFleeConfMult` | PNJ, fuite : multiplicateur des réglages | -0.5 | `Project76Profile.exe+800ED50` | Peut-être |
| `fAIFleeSuccessTimeout` | PNJ, fuite : délai avant abandon de réussite | 120 | `Project76Profile.exe+800ED90` | Peut-être |
| [[fAIForceGreetingTimer]] | PNJ, force : minuteur de salutation | 3 | `Project76Profile.exe+7FFD1A8` |  |
| [[fAIFurnitureDestinationRadius]] | PNJ, meubles : rayon de la destination | 150 | `Project76Profile.exe+7FFC848` |  |
| `fAIGreetingTimer` | PNJ : minuteur de salutation | 15 | `Project76Profile.exe+7FFD188` |  |
| `fAIHeadTrackOffsetRandomValueMax` | PNJ, regard qui suit une cible : valeur au hasard maximum de décalage | 0 | `Project76Profile.exe+7FFD308` | Peut-être |
| `fAIHeadTrackOffsetRandomValueMin` | PNJ, regard qui suit une cible : valeur au hasard minimum de décalage | 0 | `Project76Profile.exe+7FFD2E8` | Peut-être |
| `fAIHeadTrackPickNewOffsetTimer` | PNJ, regard qui suit une cible, choix : minuteur de décalage nouveau | 2 | `Project76Profile.exe+7FFD268` | Peut-être |
| `fAIHeadTrackResetPositionTimer` | PNJ, regard qui suit une cible, remise à zéro : minuteur de position | 4 | `Project76Profile.exe+7FFD288` |  |
| [[fAIHeadTrackStayInOffsetMax]] | PNJ, regard qui suit une cible : maintien dans décalage maximum | 2 | `Project76Profile.exe+7FFD2C8` |  |
| `fAIHeadTrackStayInOffsetMin` | PNJ, regard qui suit une cible : maintien dans décalage minimum | 1 | `Project76Profile.exe+7FFD2A8` | Peut-être |
| `fAIHelloTimer` | PNJ : minuteur de salutation | 30 | `Project76Profile.exe+7FFD628` |  |
| [[fAIHoldDefaultHeadTrackTimer]] | PNJ, maintien : minuteur par défaut du regard qui suit une cible | 5 | `Project76Profile.exe+7FFD248` |  |
| `fAIHorseSearchDistance` | PNJ, monture : distance de recherche | 3000 | `Project76Profile.exe+7FFEAE8` |  |
| [[fAIIdleAnimationDistance]] | PNJ, animations d'attente : distance des animations | 2000 | `Project76Profile.exe+7FFDB88` |  |
| [[fAIIdleAnimationLargeCreatureDistanceMult]] | PNJ, animations d'attente, créatures grands : multiplicateur de distance | 3 | `Project76Profile.exe+7FFDBA8` |  |
| `fAIIdleChatterDistanceSquared` | PNJ, animations d'attente, carré : distance de la voix | 1000000.0 | `Project76Profile.exe+7FFD168` | Peut-être |
| [[fAIIdleWaitTime]] | PNJ, animations d'attente : durée d'attente | 0.1 | `Project76Profile.exe+7FFCB48` |  |
| `fAIIdleWaitTimeComplexScene` | PNJ, animations d'attente, scènes complexe : durée d'attente | 3 | `Project76Profile.exe+7FFCB68` |  |
| `fAIInspectCommandTimer` | PNJ, inspection : minuteur des ordres | 5 | `Project76Profile.exe+7FFCAA8` |  |
| `fAIInteriorHeadTrackMult` | PNJ, en intérieur : multiplicateur du regard qui suit une cible | 0.5 | `Project76Profile.exe+7FFD128` | Peut-être |
| [[fAILockDoorsSeenRecentlySeconds]] | PNJ, verrouillage : les portes déjà vue la dernière fois, en secondes | 5 | `Project76Profile.exe+7FFD5A8` |  |
| `fAIMagicSpellMult` | PNJ : multiplicateur de la magie | 3 | `Project76Profile.exe+800ECD0` | Peut-être |
| `fAIMagicTimer` | PNJ : minuteur de la magie | 3 | `Project76Profile.exe+8011C70` | Peut-être |
| [[fAIMarkerDestinationRadius]] | PNJ, repères : rayon de la destination | 32 | `Project76Profile.exe+7FFC868` |  |
| `fAIMaxHeadTrackDistance` | PNJ : distance maximum du regard qui suit une cible | 400 | `Project76Profile.exe+7FFD028` |  |
| `fAIMaxHeadTrackDistanceFar` | PNJ, de loin : distance maximum du regard qui suit une cible | 3000 | `Project76Profile.exe+7FFD048` |  |
| [[fAIMaxHeadTrackDistanceFromPC]] | PNJ, PC : distance maximum du regard qui suit une cible | 2000 | `Project76Profile.exe+7FFD008` |  |
| `fAIMaxHeadTrackDistanceWhileMoving` | PNJ : distance maximum du regard qui suit une cible pendant déplacement | 250 | `Project76Profile.exe+7FFD108` |  |
| [[fAIMaxLargeCreatureHeadTrackDistance]] | PNJ, créatures grands : distance maximum du regard qui suit une cible | 12000 | `Project76Profile.exe+7FFD088` |  |
| [[fAIMaxRangeOverrideMod]] | PNJ, portée : correction maximum de remplacement | 2 | `Project76Profile.exe+7FFCA68` |  |
| `fAIMaxWanderTime` | PNJ : durée maximum de promenade | 100 | `Project76Profile.exe+7FFCB08` |  |
| `fAIMeleeHandMult` | PNJ, au corps à corps : multiplicateur des mains | 1.3 | `Project76Profile.exe+800EC90` | Peut-être |
| `fAIMinGreetingDistance` | PNJ : distance minimum de salutation | 175 | `Project76Profile.exe+7FFD148` | Peut-être |
| [[fAIMinLocationHeight]] | PNJ : hauteur minimum du lieu | 100 | `Project76Profile.exe+7FFD588` |  |
| [[fAIMinRangeOverrideMod]] | PNJ, portée : correction minimum de remplacement | 0.5 | `Project76Profile.exe+7FFCA48` |  |
| `fAIMoveCommandTimer` | PNJ, déplacement : minuteur des ordres | 20 | `Project76Profile.exe+7FFCA88` |  |
| `fAIMoveDistanceToRecalcTravelToActor` | PNJ, mise à jour, voyage vers les personnages : distance de déplacement | 100 | `Project76Profile.exe+7FFCEC8` |  |
| `fAIPatrolHysteresisWidth` | PNJ, patrouille : largeur de marge avant de changer d'avis | 25 | `Project76Profile.exe+7FFEAA8` |  |
| `fAIPatrolMinSecondsAtNormalFurniture` | PNJ : patrouille sur les meubles normals minimum, en secondes | 20 | `Project76Profile.exe+7FFEAC8` |  |
| [[fAIPercentPCapSpokenRunEndResult]] | PNJ, parole, course, fin, résultat : limite (P), en pourcentage | 0.75 | `Project76Profile.exe+7FFCA08` |  |
| [[fAIPercentSpokenRunEndResult]] | PNJ, parole, course, fin : le résultat, en pourcentage | 0.3 | `Project76Profile.exe+7FFC9E8` |  |
| [[fAIPercentSpokenRunStartSceneEnd]] | PNJ, parole, course, début, scènes : fin, en pourcentage | 0.3 | `Project76Profile.exe+7FFCA28` |  |
| `fAIPercentVoicePlayListenIdle` | PNJ, voix, lecture, écoute : les animations d'attente, en pourcentage | 70 | `Project76Profile.exe+7FFD6A8` | Peut-être |
| `fAIPursueDistanceLineOfSight` | PNJ, ligne de vue : distance de poursuite | 2500 | `Project76Profile.exe+7FFCF48` |  |
| `fAIRandomChancePlayerInterrupt` | PNJ, joueur, interruption : chance au hasard | 25 | `Project76Profile.exe+7FFD7A8` | Peut-être |
| [[fAIRandomizeInitialLocationMinRadius]] | PNJ : rayon au hasard au départ minimum du lieu | 200 | `Project76Profile.exe+7FFCF08` |  |
| `fAIRangeLineFormationSpacing` | PNJ, portée, parole : espace de la formation de groupe | 200 | `Project76Profile.exe+7FFECC8` |  |
| `fAIRangeMinOffScreenRangingSpeed` | PNJ, portée : vitesse minimum hors de l'écran | 2.5 | `Project76Profile.exe+7FFECA8` | Peut-être |
| `fAIRangeSideSwitchCooldown` | PNJ, portée, sur le côté : temps de repos de changement | 5 | `Project76Profile.exe+7FFEC68` |  |
| [[fAIRangeStartIdlingCooldown]] | PNJ, portée, début : temps de repos de « Idling » | 15 | `Project76Profile.exe+7FFEC88` |  |
| [[fAIRangeWaypointVelocityFactor]] | PNJ, portée, repères : coefficient de vitesse | 2 | `Project76Profile.exe+7FFECE8` |  |
| `fAIRangMagicSpellMult` | PNJ, « Rang » : multiplicateur de la magie | 5 | `Project76Profile.exe+800ECF0` | Peut-être |
| `fAIReturnFaceTimer` | PNJ, retour : minuteur du visage | 8 | `Project76Profile.exe+7FFC828` |  |
| [[fAIRevertToScriptTracking]] | PNJ, « Revert » vers les scripts : suivi | -3 | `Project76Profile.exe+7FFEBA8` |  |
| `fAIShoutMinAimSeconds` | PNJ, cris : visée minimum, en secondes | 2 | `Project76Profile.exe+7FFDCA8` | Peut-être |
| `fAIShoutRetryDelaySeconds` | PNJ, cris : délai d'essais, en secondes | 4 | `Project76Profile.exe+7FFDCC8` | Peut-être |
| `fAIShoutToleranceDegrees` | PNJ : marge d'erreur des cris, en degrés | 5 | `Project76Profile.exe+7FFDC88` | Peut-être |
| `fAISocialTimerForConversationsMax` | PNJ : minuteur maximum du menu social pour les dialogues | 90 | `Project76Profile.exe+7FFC688` |  |
| `fAISocialTimerForConversationsMin` | PNJ : minuteur minimum du menu social pour les dialogues | 45 | `Project76Profile.exe+7FFC6A8` |  |
| [[fAISocialTimerToWaitForEvent]] | PNJ, avant attente, événements : minuteur du menu social | 20 | `Project76Profile.exe+7FFC708` |  |
| `fAIStayAwayHysteresis` | PNJ, maintien, de loin : marge avant de changer d'avis | 25 | `Project76Profile.exe+7FFE528` |  |
| [[fAIStayonScriptHeadtrack]] | PNJ, « Stayon », scripts : le regard qui suit une cible | 20 | `Project76Profile.exe+7FFEBC8` |  |
| `fAISubtitleDurationMax` | PNJ : durée maximum des sous-titres | 6 | `Project76Profile.exe+7FFD228` |  |
| `fAISubtitleDurationMin` | PNJ : durée minimum des sous-titres | 1 | `Project76Profile.exe+7FFD208` |  |
| `fAISwitchHeadtrackTargetTimerMax` | PNJ, changement, regard qui suit une cible : minuteur maximum de la cible | 10 | `Project76Profile.exe+7FFC7E8` |  |
| `fAISwitchHeadtrackTargetTimerMin` | PNJ, changement, regard qui suit une cible : minuteur minimum de la cible | 2 | `Project76Profile.exe+7FFC808` |  |
| `fAIUpdateMovementRestrictionsDistance` | PNJ, mise à jour, déplacement : distance de limite | 48 | `Project76Profile.exe+8011C10` | Peut-être |
| `fAIUseMagicToleranceDegrees` | PNJ, utilisation : marge d'erreur de la magie, en degrés | 5 | `Project76Profile.exe+7FFDC68` |  |
| `fAIWaitingforScriptCallback` | PNJ, scripts, appels : attente | 5 | `Project76Profile.exe+7FFD5E8` | Peut-être |
| `fAIWanderDefaultMinDist` | PNJ : distance par défaut minimum de promenade | 200 | `Project76Profile.exe+7FFCB28` |  |
| [[fCheckDeadBodyTimer]] | Vérification : minuteur des corps | 20 | `Project76Profile.exe+7FFDB48` |  |
| `fCombatAbsoluteMaxRangeMult` | Combat des PNJ : multiplicateur de portée à ne pas dépasser maximum | 4 | `Project76Profile.exe+800F5D0` | Peut-être |
| [[fCombatAccuracyTargetLostMult]] | Combat des PNJ, précision, cible : multiplicateur de perte | 0 | `Project76Profile.exe+8010C90` |  |
| [[fCombatAcquireArmorFindBatteryDistance]] | Combat des PNJ, acquisition, armure, recherche : distance de la batterie | 384 | `Project76Profile.exe+800B1E0` |  |
| `fCombatAcquireObjectAvoidTargetRadius` | Combat des PNJ, ramassage d'un objet, esquive : rayon de la cible | 256 | `Project76Profile.exe+800B120` |  |
| `fCombatAcquireObjectCloseDistanceMax` | Combat des PNJ, ramassage d'un objet : distance maximum de près | 768 | `Project76Profile.exe+800AE80` |  |
| `fCombatAcquireObjectCloseDistanceMin` | Combat des PNJ, ramassage d'un objet : distance minimum de près | 256 | `Project76Profile.exe+800AE60` |  |
| `fCombatAcquireObjectDisarmedDistanceMax` | Combat des PNJ, ramassage d'un objet : distance maximum de désarmement | 2048 | `Project76Profile.exe+800AF00` |  |
| `fCombatAcquireObjectDisarmedDistanceMin` | Combat des PNJ, ramassage d'un objet : distance minimum de désarmement | 512 | `Project76Profile.exe+800AEE0` |  |
| [[fCombatAcquireObjectMaximumDistance]] | Combat des PNJ, ramassage d'un objet : distance maximum | 6144 | `Project76Profile.exe+800AE00` |  |
| `fCombatAcquireObjectMinimumTargetDistance` | Combat des PNJ, ramassage d'un objet : distance minimum de la cible | 384 | `Project76Profile.exe+800B040` |  |
| [[fCombatAcquireObjectOptimalRangeOffset]] | Combat des PNJ, ramassage d'un objet : décalage de portée idéale | 384 | `Project76Profile.exe+800AF60` |  |
| `fCombatAcquireObjectRangedDistanceMax` | Combat des PNJ, ramassage d'un objet : distance maximum à distance | 2048 | `Project76Profile.exe+800AE40` |  |
| `fCombatAcquireObjectRangedDistanceMin` | Combat des PNJ, ramassage d'un objet : distance minimum à distance | 512 | `Project76Profile.exe+800AE20` |  |
| `fCombatAcquireObjectSearchDisarmedFailedDelay` | Combat des PNJ, ramassage d'un objet, recherche, désarmement : délai d'échec | 2 | `Project76Profile.exe+800B100` |  |
| `fCombatAcquireObjectSearchDistanceBuffer` | Combat des PNJ, ramassage d'un objet, recherche : réserve de distance | 1024 | `Project76Profile.exe+800AFC0` |  |
| [[fCombatAcquireObjectSearchFailedDelay]] | Combat des PNJ, ramassage d'un objet, recherche : délai d'échec | 5 | `Project76Profile.exe+800B0E0` |  |
| `fCombatAcquireObjectSearchRadiusBuffer` | Combat des PNJ, ramassage d'un objet : réserve de rayon de recherche | 384 | `Project76Profile.exe+800AFA0` |  |
| `fCombatAcquireObjectSearchSuccessDelay` | Combat des PNJ, ramassage d'un objet, recherche : délai de réussite | 15 | `Project76Profile.exe+800B0C0` |  |
| `fCombatAcquireObjectTargetDistanceCheck` | Combat des PNJ, ramassage d'un objet, vérification : distance de la cible | 256 | `Project76Profile.exe+800B060` |  |
| [[fCombatAcquireObjectTargetSeenRecentlyTime]] | Combat des PNJ, ramassage d'un objet : durée déjà vue la dernière fois de la cible | 5 | `Project76Profile.exe+800B140` |  |
| `fCombatAcquireObjectUnarmedDistanceMax` | Combat des PNJ, ramassage d'un objet : distance maximum au corps à corps | 2048 | `Project76Profile.exe+800AEC0` |  |
| `fCombatAcquireObjectUnarmedDistanceMin` | Combat des PNJ, ramassage d'un objet : distance minimum au corps à corps | 256 | `Project76Profile.exe+800AEA0` |  |
| [[fCombatAcquireOptimalRangeAvoidTargetDistance]] | Combat des PNJ, acquisition, portée idéale, esquive : distance de la cible | 192 | `Project76Profile.exe+8003740` |  |
| [[fCombatAcquireOptimalRangeAvoidTargetOffset]] | Combat des PNJ, acquisition, portée idéale, esquive : décalage de la cible | 32 | `Project76Profile.exe+8003760` |  |
| `fCombatAcquireOptimalRangeFindPartnerDistance` | Combat des PNJ, acquisition, portée idéale, recherche : distance à deux | 768 | `Project76Profile.exe+80036E0` |  |
| `fCombatAcquireOptimalRangeInitialUpdateTime` | Combat des PNJ, acquisition, portée idéale : durée au départ de mise à jour | 1 | `Project76Profile.exe+8003700` |  |
| [[fCombatAcquireOptimalRangeMinMovementDistance]] | Combat des PNJ, acquisition, portée idéale : distance minimum de déplacement | 256 | `Project76Profile.exe+80036C0` |  |
| `fCombatAcquireOptimalRangeUpdateTime` | Combat des PNJ, acquisition, portée idéale : durée de mise à jour | 0.5 | `Project76Profile.exe+8003720` |  |
| `fCombatAcquireTargetRange` | Combat des PNJ, acquisition : portée de la cible | 128 | `Project76Profile.exe+80009A0` |  |
| `fCombatAcquireTurretTargetAngleThreshold` | Combat des PNJ, acquisition, tourelles, cible : seuil d'angle | 40 | `Project76Profile.exe+800B1A0` |  |
| `fCombatActiveCombatantAttackRangeDistance` | Combat des PNJ, activation, ennemis, attaque : distance de portée | 512 | `Project76Profile.exe+800EEB0` |  |
| [[fCombatActiveOptimalRangeMaxRangeOffset]] | Combat des PNJ, activation, portée idéale : décalage maximum de portée | 128 | `Project76Profile.exe+8003000` |  |
| [[fCombatActiveOptimalRangeTargetHeightMult]] | Combat des PNJ, activation, portée idéale, cible : multiplicateur de hauteur | 2 | `Project76Profile.exe+8002FE0` |  |
| `fCombatActivePVPCombatantAttackRangeDistance` | Combat des PNJ, activation, combat entre joueurs, ennemis, attaque : distance de portée | 1024 | `Project76Profile.exe+800EED0` |  |
| [[fCombatAdjustRangeAngleChanceMax]] | Combat des PNJ, correction, portée : chance maximum d'angle | 0.75 | `Project76Profile.exe+8003940` |  |
| [[fCombatAdjustRangeAngleChanceMin]] | Combat des PNJ, correction, portée : chance minimum d'angle | 0.5 | `Project76Profile.exe+8003920` |  |
| `fCombatAdjustRangeAngleMax` | Combat des PNJ, correction : angle maximum de portée | 45 | `Project76Profile.exe+8003900` |  |
| `fCombatAdjustRangeAngleMin` | Combat des PNJ, correction : angle minimum de portée | 30 | `Project76Profile.exe+80038E0` |  |
| [[fCombatAdjustRangeBufferDistance]] | Combat des PNJ, correction, portée : distance de réserve | 64 | `Project76Profile.exe+8003820` |  |
| `fCombatAdjustRangeChanceMax` | Combat des PNJ, correction : chance maximum de portée | 1 | `Project76Profile.exe+80037A0` |  |
| `fCombatAdjustRangeChanceMin` | Combat des PNJ, correction : chance minimum de portée | 0 | `Project76Profile.exe+8003780` |  |
| `fCombatAdjustRangeChanceTargetIncapacitatedMult` | Combat des PNJ, correction, portée, chance, cible : multiplicateur d'état à terre | 0.1 | `Project76Profile.exe+80037C0` |  |
| `fCombatAdjustRangeCrouchChance` | Combat des PNJ, correction, portée : chance accroupi | 0.75 | `Project76Profile.exe+8003980` |  |
| [[fCombatAdjustRangeCrouchDistanceMax]] | Combat des PNJ, correction, portée : distance maximum accroupi | 192 | `Project76Profile.exe+80039A0` |  |
| `fCombatAdjustRangeDelayTimeMax` | Combat des PNJ, correction, portée : durée maximum de délai | 5 | `Project76Profile.exe+80039E0` |  |
| `fCombatAdjustRangeDelayTimeMin` | Combat des PNJ, correction, portée : durée minimum de délai | 0.5 | `Project76Profile.exe+80039C0` |  |
| `fCombatAdjustRangeDirectionChanceMax` | Combat des PNJ, correction, portée : chance maximum de direction | 0.9 | `Project76Profile.exe+80038C0` |  |
| `fCombatAdjustRangeDirectionChanceMid` | Combat des PNJ, correction, portée : chance moyenne de direction | 0.5 | `Project76Profile.exe+80038A0` |  |
| `fCombatAdjustRangeDirectionChanceMin` | Combat des PNJ, correction, portée : chance minimum de direction | 0.1 | `Project76Profile.exe+8003880` |  |
| `fCombatAdjustRangeDirectionDistanceMultMax` | Combat des PNJ, correction, portée, direction : multiplicateur de distance maximum | 0.75 | `Project76Profile.exe+8003860` | Peut-être |
| `fCombatAdjustRangeDirectionDistanceMultMin` | Combat des PNJ, correction, portée, direction : multiplicateur de distance minimum | 0.25 | `Project76Profile.exe+8003840` | Peut-être |
| `fCombatAdjustRangeDistanceMultMax` | Combat des PNJ, correction, portée : multiplicateur de distance maximum | 8 | `Project76Profile.exe+8003800` |  |
| `fCombatAdjustRangeDistanceMultMin` | Combat des PNJ, correction, portée : multiplicateur de distance minimum | 4 | `Project76Profile.exe+80037E0` |  |
