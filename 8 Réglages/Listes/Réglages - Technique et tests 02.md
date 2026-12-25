---
type: "liste"
---
# Réglages - Technique et tests 02

Retour : [[Réglages - Technique et tests]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `bWriteTACOutputToFile:Debug` | Tests, test de toutes les zones. Note dans les journaux : le résultat vers les fichiers (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCFEF0` |  |
| `fAccurateOcclusionThreshold:General` | Général, précision : seuil de masquage | 768 | `Project76Profile.exe+816FE18` |  |
| `fAfkTimeoutSec:General` | Général : délai avant abandon de l'inactivité du joueur, en secondes | 1800 | `Project76Profile.exe+8068410` |  |
| [[fAutoCloseDelay\|fAutoCloseDelay:General]] | Général : délai de près automatique | 0.5 | `Project76Profile.exe+7FD4BF8` |  |
| [[fBendableSplineSagPct\|fBendableSplineSagPct:General]] | Général, « Bendable », courbe du chemin : « Sag », en pourcentage | 1.4 | `Project76Profile.exe+812C508` |  |
| `fBendableSplineSegmentLengthPct:General` | Général, « Bendable », courbe du chemin : longueur des parties, en pourcentage | 0.04 | `Project76Profile.exe+812C528` |  |
| `fBSTaskTime:General` | Général, « BS » : durée des tâches de fond | 2 | `Project76Profile.exe+812BF20` |  |
| `fChancesToPlayAlternateIntro:General` | Général, introduction à part : chance avant lecture | 0.2 | `Project76Profile.exe+8059300` |  |
| `fClientDamagePredictMultiplier:Debug` | Tests, ton jeu (client), dégâts : multiplicateur de prévision | 1 | `Project76Profile.exe+8036FF8` |  |
| `fCPUFrameLimitMS:Perfs` | Perfs, processeur : limite des images, en millisecondes | 30 | `Project76Profile.exe+8038AF8` |  |
| [[fDebugHazardReferenceRadius\|fDebugHazardReferenceRadius:Debug]] | Tests, zones dangereuses : rayon des objets placés | 1000 | `Project76Profile.exe+803AC50` |  |
| [[fDefaultSplineFlexibility\|fDefaultSplineFlexibility:General]] | Général, courbe du chemin : « Flexibility » par défaut | 0 | `Project76Profile.exe+7FE2148` |  |
| `fExpensiveFunctionThreshhold:Debug` | Tests, prix : seuil des scripts | 100 | `Project76Profile.exe+803AC20` |  |
| `fExtraTaskletBudgetMS:Papyrus` | Scripts : budget en plus de « Tasklet », en millisecondes | 1.2 | `Project76Profile.exe+806AA98` |  |
| [[fFrequency\|fFrequency:TIMING]] | TIMING : rythme | 1 | `Project76Profile.exe+803E480` |  |
| `fFriendManagerForceFailChance:Debug` | Tests, alliés, gestion, force : chance d'échec | 0 | `Project76Profile.exe+806BCD0` |  |
| `fGPUFrameLimitMS:Perfs` | Perfs, carte graphique : limite des images, en millisecondes | 30 | `Project76Profile.exe+8038AD8` |  |
| `fLegendaryLootRenderDebugSphereDuration` | Objets légendaires, butin, rendu, tests : durée de la sphère | 300 | `Project76Profile.exe+805C220` |  |
| [[fMasterFilePreLoadMB\|fMasterFilePreLoadMB:General]] | Général, difficulté, fichiers, chargement : octets | 40 | `Project76Profile.exe+7FD4970` |  |
| `fMaxAllowedDrawTime:General` | Général : arme sortie permis maximum | 100 | `Project76Profile.exe+8059EC0` |  |
| `fMaxFPS:TIMING` | TIMING : les images par seconde maximum | 70 | `Project76Profile.exe+803E400` |  |
| `fMinCategoryTime:General` | Général : durée minimum de type | 0.5 | `Project76Profile.exe+805B208` |  |
| `fMinFPS:TIMING` | TIMING : les images par seconde minimum | 15 | `Project76Profile.exe+803E3E0` |  |
| `fMinHitchTime:General` | Général : durée minimum des blocages du jeu | 100 | `Project76Profile.exe+805B1E8` |  |
| `fPerfBudgetFrameDurCpuC:Performance` | Performances, budget, processeur : durée des images (C) | 30 | `Project76Profile.exe+812CE58` |  |
| `fPerfBudgetFrameDurGpu:Performance` | Performances, budget, carte graphique : durée des images | 30 | `Project76Profile.exe+812CE78` |  |
| `fPerfBudgetUtilPctHigh:Performance` | Performances, « Util » : budget haut des performances, en pourcentage | 1.05 | `Project76Profile.exe+812CE98` |  |
| `fPerfBudgetUtilPctLow:Performance` | Performances, « Util » : budget bas des performances, en pourcentage | 0.95 | `Project76Profile.exe+812CEB8` |  |
| `fPostLoadUpdateTimeMS:Papyrus` | Scripts : durée de mise à jour après chargement, en millisecondes | 500 | `Project76Profile.exe+806AAB8` |  |
| `fPrimitiveAlphaMultiplier:General` | Général, modèles 3D : multiplicateur d'opacité | 2 | `Project76Profile.exe+7FE8C50` |  |
| `fProcessListsUpdateHighFrameRate:General` | Général, tâches de fond, liste, mise à jour : les images par seconde hauts | 30 | `Project76Profile.exe+805F478` |  |
| `fProcessListsUpdateLowFrameRate:General` | Général, tâches de fond, liste, mise à jour : les images par seconde bas | 20 | `Project76Profile.exe+805F458` |  |
| `fProcessListsUpdateTimeMax:General` | Général, tâches de fond, liste : durée maximum de mise à jour | 2 | `Project76Profile.exe+805F418` |  |
| `fProcessListsUpdateTimeMin:General` | Général, tâches de fond, liste : durée minimum de mise à jour | 0.5 | `Project76Profile.exe+805F438` |  |
| `fPRTNoDegradeRadius:General` | Général, lumière précalculée sans usure et réparation : rayon | 100 | `Project76Profile.exe+805BCC8` |  |
| [[fRwdFPS\|fRwdFPS:TIMING]] | TIMING, « Rwd » : les images par seconde | 30 | `Project76Profile.exe+803E3C0` |  |
| `fSaveGameFadeInDuration:SaveGame` | Sauvegarde, sauvegardes, jeu : durée d'apparition progressive | -1 | `Project76Profile.exe+8058A70` |  |
| `fServerDebugTextFontHeight` | Serveur, tests, texte : hauteur de la police d'écriture | 18.5 | `Project76Profile.exe+8039AE0` | Lié au serveur |
| `fShadowLightDistanceFactorOverride:Performance` | Performances, ombres, lumière, remplacement : coefficient de distance | -1 | `Project76Profile.exe+816F0D8` |  |
| `fShadowLightSettingsPerfMin:Performance` | Performances, ombres, lumière, réglages : les performances minimum | 0.0333 | `Project76Profile.exe+816F098` |  |
| `fShadowLightSettingsPerfStepDrop:Performance` | Performances, ombres, lumière, réglages, objets lâchés : étape des performances | 0.05 | `Project76Profile.exe+816F058` |  |
| `fShadowLightSettingsPerfStepRise:Performance` | Performances, ombres, lumière, réglages : hausse d'étape | 0.05 | `Project76Profile.exe+816F078` |  |
| [[fSmallObjectSize\|fSmallObjectSize:General]] | Général : taille des objets faibles | 0 | `Project76Profile.exe+7FE84E0` |  |
| `fSnapNodeNamesFontSize:Debug` | Tests, alignement, points, texte : taille de la police d'écriture | 24 | `Project76Profile.exe+7FE2C90` |  |
| [[fStallDetectionTimeoutSec\|fStallDetectionTimeoutSec:Debug]] | Tests, blocages du jeu : délai avant abandon de détection, en secondes | 60 | `Project76Profile.exe+8100B88` |  |
| `fTeleportPreloadDistance:General` | Général, voyage rapide : distance de chargement | 4096 | `Project76Profile.exe+805DAA8` |  |
| [[fTooCloseToBorderDistance\|fTooCloseToBorderDistance:General]] | Général : distance de trop près vers le bord | 1024 | `Project76Profile.exe+805DDA8` |  |
| `fUpdateBudgetMS:Papyrus` | Scripts : budget de mise à jour, en millisecondes | 1.2 | `Project76Profile.exe+806AA78` |  |
| `iAutomatedTestDuration:AutomatedTesting` | AutomatedTesting : durée de vérification automatique | 180 | `Project76Profile.exe+803EB98` |  |
| `iAutoSaveCount:SaveGame` | Sauvegarde : nombre des sauvegardes | 10 | `Project76Profile.exe+80589F0` |  |
| `iDebugForceRandomSpawnLevel:Debug` | Tests, force : niveau au hasard d'apparition | 0 | `Project76Profile.exe+7FE90E8` |  |
| `iDebugRandomDelayMaxMs:Debug` | Tests : délai au hasard maximum, en millisecondes | 2 | `Project76Profile.exe+8175678` |  |
| `iDetachedObjSamples:PAPYRUS` | Scripts, séparation, objets : échantillons | 100 | `Project76Profile.exe+803D5C0` |  |
| `iDistanceEventSamples:PAPYRUS` | Scripts, événements, échantillons : distance | 100 | `Project76Profile.exe+803D640` |  |
| [[iEnumRefsAllowedPerFrame\|iEnumRefsAllowedPerFrame:General]] | Général, « Enum », par image permis : les objets placés | 1 | `Project76Profile.exe+802CBA8` |  |
| [[iESMFileStreamerPriority\|iESMFileStreamerPriority:General]] | Général, fichiers de données : priorité de chargement progressif | 1 | `Project76Profile.exe+7FD49B0` |  |
| `iExplosionDebug` | Explosions : les tests | 0 | `Project76Profile.exe+8061130` |  |
| [[iFPSClamp\|iFPSClamp:General]] | Général : limite des images par seconde | 0 | `Project76Profile.exe+805A540` |  |
| `iFunctionMsgsSamples:PAPYRUS` | Scripts, texte : échantillons | 100 | `Project76Profile.exe+803D500` |  |
| [[iIntroSequencePriority\|iIntroSequencePriority:General]] | Général, introduction : priorité de la série | 3 | `Project76Profile.exe+8169478` |  |
| [[iLargeIntRefCount\|iLargeIntRefCount:General]] | Général, « Int » grand : nombre des objets placés | 1000 | `Project76Profile.exe+7FD42B8` |  |
| `iLOSEventSamples:PAPYRUS` | Scripts, ligne de vue, événements : échantillons | 100 | `Project76Profile.exe+803D600` |  |
| [[iMaxAllocatedMemoryBytes\|iMaxAllocatedMemoryBytes:Papyrus]] | Scripts, « Allocated », mémoire : octets maximum | 153600 | `Project76Profile.exe+806AB18` |  |
| `iMaxBTCBackupCount:General` | Général, « BTC » : nombre maximum de la copie de secours | 5 | `Project76Profile.exe+7FE0A10` |  |
| `iMaxDetachedObj:PAPYRUS` | Scripts, séparation : les objets maximum | 100 | `Project76Profile.exe+803D5A0` |  |
| `iMaxDistanceEvent:PAPYRUS` | Scripts, événements : distance maximum | 100 | `Project76Profile.exe+803D620` |  |
| `iMaxFunctionMsgs:PAPYRUS` | Scripts : le texte maximum | 100 | `Project76Profile.exe+803D4E0` |  |
| `iMaxJobThreads:General` | Général, tâches de fond : les calculs en parallèle maximum | 0 | `Project76Profile.exe+8059E60` |  |
| `iMaxLOSEvent:PAPYRUS` | Scripts, ligne de vue : les événements maximum | 100 | `Project76Profile.exe+803D5E0` |  |
| [[iMaxMemoryPageSize\|iMaxMemoryPageSize:Papyrus]] | Scripts, mémoire : taille maximum des pages | 512 | `Project76Profile.exe+806AAF8` |  |
| `iMaxPageMemory:PAPYRUS` | Scripts, pages : la mémoire maximum | 153600 | `Project76Profile.exe+803D520` |  |
| `iMaxPersist:PAPYRUS` | Scripts : valeur maximum continue | 1000 | `Project76Profile.exe+803D560` |  |
| `iMaxRunningStacks:PAPYRUS` | Scripts, course : le cumul maximum | 100 | `Project76Profile.exe+803D460` |  |
| [[iMaxStackDepth\|iMaxStackDepth:Papyrus]] | Scripts : profondeur maximum du cumul | 100 | `Project76Profile.exe+806AB38` |  |
| `iMaxSuspendedStacks:PAPYRUS` | Scripts : le cumul suspendue maximum | 100 | `Project76Profile.exe+803D4A0` |  |
| `iMaxTimers:PAPYRUS` | Scripts : minuteur maximum | 50 | `Project76Profile.exe+803D420` |  |
| `iMinColTriCount:TestAllCells` | Test de toutes les zones, couleur : nombre minimum des modèles 3D | 40 | `Project76Profile.exe+7FD4830` |  |
| `iMinGeomTriCount:TestAllCells` | Test de toutes les zones : nombre minimum des modèles 3D | 40 | `Project76Profile.exe+7FD4810` |  |
| [[iMinMemoryPageSize\|iMinMemoryPageSize:Papyrus]] | Scripts, mémoire : taille minimum des pages | 128 | `Project76Profile.exe+806AAD8` |  |
| `iNumBitsForFullySeen:General` | Général, bits : nombre en entier déjà vue | 248 | `Project76Profile.exe+805B328` |  |
| `iNumHWThreads:General` | Général, matériel, calculs en parallèle : nombre | 4 | `Project76Profile.exe+7FD3E98` |  |
| `iPageMemorySamples:PAPYRUS` | Scripts, pages, mémoire : échantillons | 100 | `Project76Profile.exe+803D540` |  |
| `iPersistSamples:PAPYRUS` | Scripts : échantillons continu | 100 | `Project76Profile.exe+803D580` |  |
| [[iPostProcessMilliseconds\|iPostProcessMilliseconds:BackgroundLoad]] | BackgroundLoad : après les tâches de fond, en millisecondes | 2 | `Project76Profile.exe+812BEA0` |  |
| `iPostProcessMillisecondsEditor:BackgroundLoad` | BackgroundLoad : l'éditeur après les tâches de fond, en millisecondes | 50 | `Project76Profile.exe+812BEE0` |  |
| `iPostProcessMillisecondsLoadingQueuedPriority:BackgroundLoad` | BackgroundLoad, chargement : priorité de la liste après les tâches de fond, en millisecondes | 20 | `Project76Profile.exe+812BEC0` |  |
| `iPostProcessTaskWarningMilliseconds:BackgroundLoad` | BackgroundLoad, tâches de fond : alerte après les tâches de fond, en millisecondes | 20 | `Project76Profile.exe+812BF00` |  |
| `iPreloadSizeLimit:General` | Général : taille limite de chargement | 419430400 | `Project76Profile.exe+8169458` |  |
| [[iPreloadSizeLimitDefault\|iPreloadSizeLimitDefault:General]] | Général : taille limite par défaut de chargement | 26214400 | `Project76Profile.exe+8169498` |  |
| `iProcessAffinity:General` | Général, tâches de fond : « Affinity » | 0 | `Project76Profile.exe+8175638` |  |
| `iRemoteDebuggingPort:Papyrus` | Scripts, de loin, tests : l'adresse réseau | 20549 | `Project76Profile.exe+806AC18` |  |
| `iRespawnMenuDebugIndex` | Réapparition, menus : numéro des tests | 0 | `Project76Profile.exe+7FCFC70` |  |
| `iRunningStacksSamples:PAPYRUS` | Scripts, course, cumul : échantillons | 100 | `Project76Profile.exe+803D480` |  |
| [[iSaveGameBackupCount\|iSaveGameBackupCount:SaveGame]] | Sauvegarde, sauvegardes, jeu : nombre de la copie de secours | 5 | `Project76Profile.exe+8058950` |  |
| `iShockDebug` | Électricité : les tests | 0 | `Project76Profile.exe+801DC18` |  |
| `iShowDejaFrameCounterAutomatically:Debug` | Tests, affichage, « Deja », images : le compteur automatique | 0 | `Project76Profile.exe+8059F20` |  |
| `iShowPerformanceMetrics:Debug` | Tests, affichage, performances : les mesures techniques | 0 | `Project76Profile.exe+8038BB8` |  |
| `iSprayDecalsDebug` | Jet, traces (sang, impacts) : les tests | 0 | `Project76Profile.exe+7FD7020` |  |
| [[iStoryManagerLoggingEvent\|iStoryManagerLoggingEvent:General]] | Général, histoire, gestion, journal technique : les événements | -1 | `Project76Profile.exe+8032BB0` |  |
| `iSuspendedStacksSamples:PAPYRUS` | Scripts, cumul suspendue : échantillons | 100 | `Project76Profile.exe+803D4C0` |  |
| [[iTimersSamples\|iTimersSamples:PAPYRUS]] | Scripts, échantillons : minuteur | 100 | `Project76Profile.exe+803D440` |  |
| [[iUpdateDetectionsAllowedPerFrame\|iUpdateDetectionsAllowedPerFrame:General]] | Général, mise à jour, par image permis : détection | 10000 | `Project76Profile.exe+802CBC8` |  |
| `iWarningMinimumDiskSpaceSize:SaveGame` | Sauvegarde, alerte, disque : taille minimum d'espace | 26214400 | `Project76Profile.exe+8175378` |  |
| `iX:SAMPLE` | SAMPLE : valeur, axe X | -1 | `Project76Profile.exe+803C9F0` |  |
| `iX:TIMING` | TIMING : valeur, axe X | -1 | `Project76Profile.exe+803E420` |  |
| `iX:WARNINGS` | WARNINGS : valeur, axe X | 30 | `Project76Profile.exe+803CCA0` |  |
| `iY:SAMPLE` | SAMPLE : valeur, axe Y | 30 | `Project76Profile.exe+803CA10` |  |
| `iY:TIMING` | TIMING : valeur, axe Y | 30 | `Project76Profile.exe+803E440` |  |
| `iY:WARNINGS` | WARNINGS : valeur, axe Y | 30 | `Project76Profile.exe+803CCC0` |  |
| `uBaseGarbageCleanCount:General` | Général, nettoyage mémoire : nombre de base de suppression | 3 | `Project76Profile.exe+8175F10` |  |
| `uClearAllGarbageThreshold:General` | Général, suppression, dans tous les cas : seuil du nettoyage mémoire | 20000 | `Project76Profile.exe+8175F70` |  |
| `uCurrentTab:TIMING` | TIMING : les pages en cours | 0 | `Project76Profile.exe+803E4A0` |  |
| `uDefaultCombinedObjectLevelsXY:General` | Général : niveau par défaut des objets groupés, axes X et Y | 2 | `Project76Profile.exe+7FE8610` |  |
| `uDefaultCombinedObjectLevelsZ:General` | Général : niveau par défaut des objets groupés, axe Z | 4 | `Project76Profile.exe+7FE8630` |  |
| `uDefaultDetachCountdown:General` | Général : minuteur par défaut de séparation | 0 | `Project76Profile.exe+7FDA888` |  |
| `uDetachPerFrameHeavyThreshold:General` | Général, séparation : seuil lourd par image | 50 | `Project76Profile.exe+7FDA848` |  |
| `uDetachPerFrameMaxHeavy:General` | Général, par image : séparation maximum lourd | 15 | `Project76Profile.exe+7FDA828` |  |
| `uDetachPerFrameMaxNormal:General` | Général, par image : séparation maximum normal | 1 | `Project76Profile.exe+7FDA808` |  |
| [[uDrawCallsLimit\|uDrawCallsLimit:Perfs]] | Perfs, rendu : limite des appels | 2500 | `Project76Profile.exe+8038B18` |  |
| `uESMPageCacheMaxPageCount:General` | Général, fichiers de données, pages : nombre maximum des données gardées | 5000 | `Project76Profile.exe+805A580` |  |
| `uFakeStreamInstallETA:StreamInstall` | StreamInstall, remplaçant, installation en cours : « ETA » | 600 | `Project76Profile.exe+8059CE0` |  |
| [[uGridsToLoad\|uGridsToLoad:General]] | Général : la grille avant chargement | 5 | `Project76Profile.exe+7FDAA90` |  |
| `uiMaxCoreDumps:Debug` | Tests, noyau : le journal technique maximum | 4 | `Project76Profile.exe+8100738` |  |
| `uiMaxStackRecursion:Debug` | Tests, cumul : « Recursion » maximum | 50 | `Project76Profile.exe+8100718` |  |
| `uiMaxTrackedBNetEvents:Debug` | Tests, suivi, réseau : les événements maximum, part de bleu | 200 | `Project76Profile.exe+8034608` |  |
| `uImGuiHitDataMaxEntries:Debug` | Tests, fenêtres de test, impact, données : « Entries » maximum | 128 | `Project76Profile.exe+803BFA0` |  |
| `uImGuiRemotePort:Debug` | Tests, fenêtres de test, de loin : l'adresse réseau | 37441 | `Project76Profile.exe+8059F40` |  |
| `uLargeCleanCount:General` | Général : nombre de suppression grand | 20 | `Project76Profile.exe+8175F50` |  |
| `uLargeThreshold:General` | Général : seuil grand | 10000 | `Project76Profile.exe+8175FB0` |  |
| `uLightingLimitGpuMs:Perfs` | Perfs, lumière, carte graphique : limite, en millisecondes | 10 | `Project76Profile.exe+8038B98` |  |
| `uLineCountWrap:Debug` | Tests, retour à la ligne : nombre de la parole | 34 | `Project76Profile.exe+8039BE0` |  |
| `uLockManagerUpdateRateMs:Papyrus` | Scripts, verrouillage, gestion : rythme de mise à jour, en millisecondes | 2500 | `Project76Profile.exe+806A318` |  |
| `uMaterialCountLimit:Perfs` | Perfs, matières : limite de nombre | 1000 | `Project76Profile.exe+8038B78` |  |
| `uMaximumDestructibleSwapPerFrame:General` | Général, objets destructibles, par image : changement maximum | 10 | `Project76Profile.exe+7FD4AA0` |  |
| `uMedCleanCount:General` | Général : nombre de suppression moyen | 10 | `Project76Profile.exe+8175F30` |  |
| `uMedThreshold:General` | Général : seuil moyen | 2000 | `Project76Profile.exe+8175F90` |  |
| [[uPerfBudgetResultsDelay\|uPerfBudgetResultsDelay:Performance]] | Performances, budget : délai du résultat | 30 | `Project76Profile.exe+812CE38` |  |
| `uPolyLimit:Perfs` | Perfs : limite des modèles 3D | 1500000 | `Project76Profile.exe+8038B38` |  |
| [[uPreattachedDetachCountdown\|uPreattachedDetachCountdown:General]] | Général, « Preattached » : minuteur de séparation | 1800 | `Project76Profile.exe+7FDA8A8` |  |
| `uPRTDisableCeiling:General` | Général, lumière précalculée, désactivation : le bâtiment | 0 | `Project76Profile.exe+805AEF0` |  |
| [[uRunningLatentStacksTimeWarningThreshold\|uRunningLatentStacksTimeWarningThreshold:Papyrus]] | Scripts, course, cumul en attente, durée : seuil d'alerte | 5000 | `Project76Profile.exe+806AD38` |  |
| `uRunningLatentStacksWarningThreshold:Papyrus` | Scripts, course, cumul en attente : seuil d'alerte | 1000 | `Project76Profile.exe+806ACF8` |  |
| [[uRunningStacksTimeWarningThreshold\|uRunningStacksTimeWarningThreshold:Papyrus]] | Scripts, course, cumul, durée : seuil d'alerte | 5000 | `Project76Profile.exe+806ACD8` |  |
| `uRunningStacksWarningThreshold:Papyrus` | Scripts, course, cumul : seuil d'alerte | 200 | `Project76Profile.exe+806ACB8` |  |
| `uScreenshotFastDelayTimer:General` | Général, captures d'écran : minuteur de délai rapide | 200 | `Project76Profile.exe+8049030` |  |
| `uScreenshotSlowDelayTimer:General` | Général, captures d'écran : minuteur de délai lent | 5000 | `Project76Profile.exe+8049010` |  |
| `uSharedMemoryBufferSize:Debug` | Tests, partage, mémoire : taille de réserve | 13888 | `Project76Profile.exe+8100820` |  |
| [[uStackMemoryTimeWarningThreshold\|uStackMemoryTimeWarningThreshold:Papyrus]] | Scripts, cumul, mémoire, durée : seuil d'alerte | 5000 | `Project76Profile.exe+806AD18` |  |
| `uStallCheckFrequencySec:Debug` | Tests, blocages du jeu : rythme de vérification, en secondes | 1 | `Project76Profile.exe+8100B48` |  |
| [[uStatsWarningFrequencyProdMs\|uStatsWarningFrequencyProdMs:Papyrus]] | Scripts, statistiques, « Prod » : rythme d'alerte, en millisecondes | 60000 | `Project76Profile.exe+806AC38` |  |
| `uTextureMemoryLimit:Perfs` | Perfs, textures : limite de la mémoire | 2000000000 | `Project76Profile.exe+8038B58` |  |
| [[uWaitingStacksTimeWarningThreshold\|uWaitingStacksTimeWarningThreshold:Papyrus]] | Scripts, attente, cumul, durée : seuil d'alerte | 5000 | `Project76Profile.exe+806AC98` |  |
| `uWaitingStacksWarningThreshold:Papyrus` | Scripts, attente, cumul : seuil d'alerte | 100 | `Project76Profile.exe+806AC78` |  |
