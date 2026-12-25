---
type: "liste"
---
# Réglages - Technique et tests 02

Retour : [[Réglages - Technique et tests]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `bWriteTACOutputToFile:Debug` | Test : « write » + « tac » + sortie + vers + fichier (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCFEF0` |  |
| `fAccurateOcclusionThreshold:General` | Général : « accurate » + objet caché + seuil | 768 | `Project76Profile.exe+816FE18` |  |
| `fAfkTimeoutSec:General` | Général : joueur inactif + délai dépassé + secondes | 1800 | `Project76Profile.exe+8068410` |  |
| [[fAutoCloseDelay\|fAutoCloseDelay:General]] | Général : automatique + proche/fermer + délai | 0.5 | `Project76Profile.exe+7FD4BF8` |  |
| [[fBendableSplineSagPct\|fBendableSplineSagPct:General]] | Général : « bendable » + courbe + « sag » + pourcentage | 1.4 | `Project76Profile.exe+812C508` |  |
| `fBendableSplineSegmentLengthPct:General` | Général : « bendable » + courbe + segment + longueur + pourcentage | 0.04 | `Project76Profile.exe+812C528` |  |
| `fBSTaskTime:General` | Général : « bs » + tâche + temps | 2 | `Project76Profile.exe+812BF20` |  |
| `fChancesToPlayAlternateIntro:General` | Général : chance + vers + jouer + autre + introduction | 0.2 | `Project76Profile.exe+8059300` |  |
| `fClientDamagePredictMultiplier:Debug` | Test : client + dégâts + « predict » + multiplicateur | 1 | `Project76Profile.exe+8036FF8` |  |
| `fCPUFrameLimitMS:Perfs` | Perfs : « cpu » + image + limite + millisecondes | 30 | `Project76Profile.exe+8038AF8` |  |
| [[fDebugHazardReferenceRadius\|fDebugHazardReferenceRadius:Debug]] | Test : test/débogage + danger + référence + rayon | 1000 | `Project76Profile.exe+803AC50` |  |
| [[fDefaultSplineFlexibility\|fDefaultSplineFlexibility:General]] | Général : par défaut + courbe + « flexibility » | 0 | `Project76Profile.exe+7FE2148` |  |
| `fExpensiveFunctionThreshhold:Debug` | Test : « expensive » + fonction + « threshhold » | 100 | `Project76Profile.exe+803AC20` |  |
| `fExtraTaskletBudgetMS:Papyrus` | Scripts : supplémentaire + « tasklet » + budget + millisecondes | 1.2 | `Project76Profile.exe+806AA98` |  |
| [[fFrequency\|fFrequency:TIMING]] | TIMING : fréquence | 1 | `Project76Profile.exe+803E480` |  |
| `fFriendManagerForceFailChance:Debug` | Test : ami + gestionnaire + force + échec + chance | 0 | `Project76Profile.exe+806BCD0` |  |
| `fGPUFrameLimitMS:Perfs` | Perfs : « gpu » + image + limite + millisecondes | 30 | `Project76Profile.exe+8038AD8` |  |
| `fLegendaryLootRenderDebugSphereDuration` | légendaire + butin + rendu graphique + test/débogage + sphère + durée | 300 | `Project76Profile.exe+805C220` |  |
| [[fMasterFilePreLoadMB\|fMasterFilePreLoadMB:General]] | Général : maître + fichier + avant + chargement + « mb » | 40 | `Project76Profile.exe+7FD4970` |  |
| `fMaxAllowedDrawTime:General` | Général : maximum + autorisé + affichage/dégainer + temps | 100 | `Project76Profile.exe+8059EC0` |  |
| `fMaxFPS:TIMING` | TIMING : maximum + images par seconde | 70 | `Project76Profile.exe+803E400` |  |
| `fMinCategoryTime:General` | Général : minimum + catégorie + temps | 0.5 | `Project76Profile.exe+805B208` |  |
| `fMinFPS:TIMING` | TIMING : minimum + images par seconde | 15 | `Project76Profile.exe+803E3E0` |  |
| `fMinHitchTime:General` | Général : minimum + « hitch » + temps | 100 | `Project76Profile.exe+805B1E8` |  |
| `fPerfBudgetFrameDurCpuC:Performance` | Performance : performance + budget + image + durée + « cpu » + C | 30 | `Project76Profile.exe+812CE58` |  |
| `fPerfBudgetFrameDurGpu:Performance` | Performance : performance + budget + image + durée + « gpu » | 30 | `Project76Profile.exe+812CE78` |  |
| `fPerfBudgetUtilPctHigh:Performance` | Performance : performance + budget + « util » + pourcentage + haut | 1.05 | `Project76Profile.exe+812CE98` |  |
| `fPerfBudgetUtilPctLow:Performance` | Performance : performance + budget + « util » + pourcentage + bas | 0.95 | `Project76Profile.exe+812CEB8` |  |
| `fPostLoadUpdateTimeMS:Papyrus` | Scripts : après + chargement + mise à jour + temps + millisecondes | 500 | `Project76Profile.exe+806AAB8` |  |
| `fPrimitiveAlphaMultiplier:General` | Général : forme simple + transparence + multiplicateur | 2 | `Project76Profile.exe+7FE8C50` |  |
| `fProcessListsUpdateHighFrameRate:General` | Général : traitement + liste + mise à jour + haut + image + taux/rythme | 30 | `Project76Profile.exe+805F478` |  |
| `fProcessListsUpdateLowFrameRate:General` | Général : traitement + liste + mise à jour + bas + image + taux/rythme | 20 | `Project76Profile.exe+805F458` |  |
| `fProcessListsUpdateTimeMax:General` | Général : traitement + liste + mise à jour + temps + maximum | 2 | `Project76Profile.exe+805F418` |  |
| `fProcessListsUpdateTimeMin:General` | Général : traitement + liste + mise à jour + temps + minimum | 0.5 | `Project76Profile.exe+805F438` |  |
| `fPRTNoDegradeRadius:General` | Général : « prt » + sans + « degrade » + rayon | 100 | `Project76Profile.exe+805BCC8` |  |
| [[fRwdFPS\|fRwdFPS:TIMING]] | TIMING : « rwd » + images par seconde | 30 | `Project76Profile.exe+803E3C0` |  |
| `fSaveGameFadeInDuration:SaveGame` | Sauvegarde : sauvegarde + jeu + fondu + dans + durée | -1 | `Project76Profile.exe+8058A70` |  |
| `fServerDebugTextFontHeight` | serveur + test/débogage + texte + police + hauteur | 18.5 | `Project76Profile.exe+8039AE0` | Lié au serveur |
| `fShadowLightDistanceFactorOverride:Performance` | Performance : ombre + lumière/léger + distance + facteur + remplacer | -1 | `Project76Profile.exe+816F0D8` |  |
| `fShadowLightSettingsPerfMin:Performance` | Performance : ombre + lumière/léger + réglages + performance + minimum | 0.0333 | `Project76Profile.exe+816F098` |  |
| `fShadowLightSettingsPerfStepDrop:Performance` | Performance : ombre + lumière/léger + réglages + performance + pas/étape + lâcher | 0.05 | `Project76Profile.exe+816F058` |  |
| `fShadowLightSettingsPerfStepRise:Performance` | Performance : ombre + lumière/léger + réglages + performance + pas/étape + « rise » | 0.05 | `Project76Profile.exe+816F078` |  |
| [[fSmallObjectSize\|fSmallObjectSize:General]] | Général : petit + objet + taille | 0 | `Project76Profile.exe+7FE84E0` |  |
| `fSnapNodeNamesFontSize:Debug` | Test : accrochage + nœud + nom + police + taille | 24 | `Project76Profile.exe+7FE2C90` |  |
| [[fStallDetectionTimeoutSec\|fStallDetectionTimeoutSec:Debug]] | Test : « stall » + détection + délai dépassé + secondes | 60 | `Project76Profile.exe+8100B88` |  |
| `fTeleportPreloadDistance:General` | Général : téléportation + préchargement + distance | 4096 | `Project76Profile.exe+805DAA8` |  |
| [[fTooCloseToBorderDistance\|fTooCloseToBorderDistance:General]] | Général : trop + proche/fermer + vers + bordure + distance | 1024 | `Project76Profile.exe+805DDA8` |  |
| `fUpdateBudgetMS:Papyrus` | Scripts : mise à jour + budget + millisecondes | 1.2 | `Project76Profile.exe+806AA78` |  |
| `iAutomatedTestDuration:AutomatedTesting` | AutomatedTesting : « automated » + test + durée | 180 | `Project76Profile.exe+803EB98` |  |
| `iAutoSaveCount:SaveGame` | Sauvegarde : automatique + sauvegarde + nombre | 10 | `Project76Profile.exe+80589F0` |  |
| `iDebugForceRandomSpawnLevel:Debug` | Test : test/débogage + force + hasard + apparition + niveau | 0 | `Project76Profile.exe+7FE90E8` |  |
| `iDebugRandomDelayMaxMs:Debug` | Test : test/débogage + hasard + délai + maximum + millisecondes | 2 | `Project76Profile.exe+8175678` |  |
| `iDetachedObjSamples:PAPYRUS` | Scripts : « detached » + objet + échantillons | 100 | `Project76Profile.exe+803D5C0` |  |
| `iDistanceEventSamples:PAPYRUS` | Scripts : distance + événement + échantillons | 100 | `Project76Profile.exe+803D640` |  |
| [[iEnumRefsAllowedPerFrame\|iEnumRefsAllowedPerFrame:General]] | Général : « enum » + objet placé + autorisé + par + image | 1 | `Project76Profile.exe+802CBA8` |  |
| [[iESMFileStreamerPriority\|iESMFileStreamerPriority:General]] | Général : « esm » + fichier + « streamer » + priorité | 1 | `Project76Profile.exe+7FD49B0` |  |
| `iExplosionDebug` | explosion + test/débogage | 0 | `Project76Profile.exe+8061130` |  |
| [[iFPSClamp\|iFPSClamp:General]] | Général : images par seconde + limite | 0 | `Project76Profile.exe+805A540` |  |
| `iFunctionMsgsSamples:PAPYRUS` | Scripts : fonction + message + échantillons | 100 | `Project76Profile.exe+803D500` |  |
| [[iIntroSequencePriority\|iIntroSequencePriority:General]] | Général : introduction + « sequence » + priorité | 3 | `Project76Profile.exe+8169478` |  |
| [[iLargeIntRefCount\|iLargeIntRefCount:General]] | Général : grand + « int » + objet placé + nombre | 1000 | `Project76Profile.exe+7FD42B8` |  |
| `iLOSEventSamples:PAPYRUS` | Scripts : ligne de vue + événement + échantillons | 100 | `Project76Profile.exe+803D600` |  |
| [[iMaxAllocatedMemoryBytes\|iMaxAllocatedMemoryBytes:Papyrus]] | Scripts : maximum + « allocated » + mémoire + « bytes » | 153600 | `Project76Profile.exe+806AB18` |  |
| `iMaxBTCBackupCount:General` | Général : maximum + « btc » + « backup » + nombre | 5 | `Project76Profile.exe+7FE0A10` |  |
| `iMaxDetachedObj:PAPYRUS` | Scripts : maximum + « detached » + objet | 100 | `Project76Profile.exe+803D5A0` |  |
| `iMaxDistanceEvent:PAPYRUS` | Scripts : maximum + distance + événement | 100 | `Project76Profile.exe+803D620` |  |
| `iMaxFunctionMsgs:PAPYRUS` | Scripts : maximum + fonction + message | 100 | `Project76Profile.exe+803D4E0` |  |
| `iMaxJobThreads:General` | Général : maximum + « job » + fil d'exécution | 0 | `Project76Profile.exe+8059E60` |  |
| `iMaxLOSEvent:PAPYRUS` | Scripts : maximum + ligne de vue + événement | 100 | `Project76Profile.exe+803D5E0` |  |
| [[iMaxMemoryPageSize\|iMaxMemoryPageSize:Papyrus]] | Scripts : maximum + mémoire + page + taille | 512 | `Project76Profile.exe+806AAF8` |  |
| `iMaxPageMemory:PAPYRUS` | Scripts : maximum + page + mémoire | 153600 | `Project76Profile.exe+803D520` |  |
| `iMaxPersist:PAPYRUS` | Scripts : maximum + « persist » | 1000 | `Project76Profile.exe+803D560` |  |
| `iMaxRunningStacks:PAPYRUS` | Scripts : maximum + course + piles | 100 | `Project76Profile.exe+803D460` |  |
| [[iMaxStackDepth\|iMaxStackDepth:Papyrus]] | Scripts : maximum + pile + profondeur | 100 | `Project76Profile.exe+806AB38` |  |
| `iMaxSuspendedStacks:PAPYRUS` | Scripts : maximum + « suspended » + piles | 100 | `Project76Profile.exe+803D4A0` |  |
| `iMaxTimers:PAPYRUS` | Scripts : maximum + minuteur | 50 | `Project76Profile.exe+803D420` |  |
| `iMinColTriCount:TestAllCells` | TestAllCells : minimum + « col » + triangle + nombre | 40 | `Project76Profile.exe+7FD4830` |  |
| `iMinGeomTriCount:TestAllCells` | TestAllCells : minimum + « geom » + triangle + nombre | 40 | `Project76Profile.exe+7FD4810` |  |
| [[iMinMemoryPageSize\|iMinMemoryPageSize:Papyrus]] | Scripts : minimum + mémoire + page + taille | 128 | `Project76Profile.exe+806AAD8` |  |
| `iNumBitsForFullySeen:General` | Général : nombre + « bits » + pour + « fully » + vu | 248 | `Project76Profile.exe+805B328` |  |
| `iNumHWThreads:General` | Général : nombre + « hw » + fil d'exécution | 4 | `Project76Profile.exe+7FD3E98` |  |
| `iPageMemorySamples:PAPYRUS` | Scripts : page + mémoire + échantillons | 100 | `Project76Profile.exe+803D540` |  |
| `iPersistSamples:PAPYRUS` | Scripts : « persist » + échantillons | 100 | `Project76Profile.exe+803D580` |  |
| [[iPostProcessMilliseconds\|iPostProcessMilliseconds:BackgroundLoad]] | BackgroundLoad : après + traitement + « milliseconds » | 2 | `Project76Profile.exe+812BEA0` |  |
| `iPostProcessMillisecondsEditor:BackgroundLoad` | BackgroundLoad : après + traitement + « milliseconds » + « editor » | 50 | `Project76Profile.exe+812BEE0` |  |
| `iPostProcessMillisecondsLoadingQueuedPriority:BackgroundLoad` | BackgroundLoad : après + traitement + « milliseconds » + chargement + « queued » + priorité | 20 | `Project76Profile.exe+812BEC0` |  |
| `iPostProcessTaskWarningMilliseconds:BackgroundLoad` | BackgroundLoad : après + traitement + tâche + avertissement + « milliseconds » | 20 | `Project76Profile.exe+812BF00` |  |
| `iPreloadSizeLimit:General` | Général : préchargement + taille + limite | 419430400 | `Project76Profile.exe+8169458` |  |
| [[iPreloadSizeLimitDefault\|iPreloadSizeLimitDefault:General]] | Général : préchargement + taille + limite + par défaut | 26214400 | `Project76Profile.exe+8169498` |  |
| `iProcessAffinity:General` | Général : traitement + « affinity » | 0 | `Project76Profile.exe+8175638` |  |
| `iRemoteDebuggingPort:Papyrus` | Scripts : distant + « debugging » + « port » | 20549 | `Project76Profile.exe+806AC18` |  |
| `iRespawnMenuDebugIndex` | réapparition + menu + test/débogage + indice | 0 | `Project76Profile.exe+7FCFC70` |  |
| `iRunningStacksSamples:PAPYRUS` | Scripts : course + piles + échantillons | 100 | `Project76Profile.exe+803D480` |  |
| [[iSaveGameBackupCount\|iSaveGameBackupCount:SaveGame]] | Sauvegarde : sauvegarde + jeu + « backup » + nombre | 5 | `Project76Profile.exe+8058950` |  |
| `iShockDebug` | choc électrique + test/débogage | 0 | `Project76Profile.exe+801DC18` |  |
| `iShowDejaFrameCounterAutomatically:Debug` | Test : afficher + « deja » + image + « counter » + « automatically » | 0 | `Project76Profile.exe+8059F20` |  |
| `iShowPerformanceMetrics:Debug` | Test : afficher + « performance » + « metrics » | 0 | `Project76Profile.exe+8038BB8` |  |
| `iSprayDecalsDebug` | dispersion + traces au mur/sol + test/débogage | 0 | `Project76Profile.exe+7FD7020` |  |
| [[iStoryManagerLoggingEvent\|iStoryManagerLoggingEvent:General]] | Général : « story » + gestionnaire + journal + événement | -1 | `Project76Profile.exe+8032BB0` |  |
| `iSuspendedStacksSamples:PAPYRUS` | Scripts : « suspended » + piles + échantillons | 100 | `Project76Profile.exe+803D4C0` |  |
| [[iTimersSamples\|iTimersSamples:PAPYRUS]] | Scripts : minuteur + échantillons | 100 | `Project76Profile.exe+803D440` |  |
| [[iUpdateDetectionsAllowedPerFrame\|iUpdateDetectionsAllowedPerFrame:General]] | Général : mise à jour + détection + autorisé + par + image | 10000 | `Project76Profile.exe+802CBC8` |  |
| `iWarningMinimumDiskSpaceSize:SaveGame` | Sauvegarde : avertissement + minimum + « disk » + espace + taille | 26214400 | `Project76Profile.exe+8175378` |  |
| `iX:SAMPLE` | SAMPLE : X | -1 | `Project76Profile.exe+803C9F0` |  |
| `iX:TIMING` | TIMING : X | -1 | `Project76Profile.exe+803E420` |  |
| `iX:WARNINGS` | WARNINGS : X | 30 | `Project76Profile.exe+803CCA0` |  |
| `iY:SAMPLE` | SAMPLE : Y | 30 | `Project76Profile.exe+803CA10` |  |
| `iY:TIMING` | TIMING : Y | 30 | `Project76Profile.exe+803E440` |  |
| `iY:WARNINGS` | WARNINGS : Y | 30 | `Project76Profile.exe+803CCC0` |  |
| `uBaseGarbageCleanCount:General` | Général : base + « garbage » + nettoyage + nombre | 3 | `Project76Profile.exe+8175F10` |  |
| `uClearAllGarbageThreshold:General` | Général : « clear » + tout + « garbage » + seuil | 20000 | `Project76Profile.exe+8175F70` |  |
| `uCurrentTab:TIMING` | TIMING : actuel + onglet | 0 | `Project76Profile.exe+803E4A0` |  |
| `uDefaultCombinedObjectLevelsXY:General` | Général : par défaut + combiné + objet + niveau + « xy » | 2 | `Project76Profile.exe+7FE8610` |  |
| `uDefaultCombinedObjectLevelsZ:General` | Général : par défaut + combiné + objet + niveau + Z | 4 | `Project76Profile.exe+7FE8630` |  |
| `uDefaultDetachCountdown:General` | Général : par défaut + détacher + « countdown » | 0 | `Project76Profile.exe+7FDA888` |  |
| `uDetachPerFrameHeavyThreshold:General` | Général : détacher + par + image + lourd + seuil | 50 | `Project76Profile.exe+7FDA848` |  |
| `uDetachPerFrameMaxHeavy:General` | Général : détacher + par + image + maximum + lourd | 15 | `Project76Profile.exe+7FDA828` |  |
| `uDetachPerFrameMaxNormal:General` | Général : détacher + par + image + maximum + normal | 1 | `Project76Profile.exe+7FDA808` |  |
| [[uDrawCallsLimit\|uDrawCallsLimit:Perfs]] | Perfs : affichage/dégainer + « calls » + limite | 2500 | `Project76Profile.exe+8038B18` |  |
| `uESMPageCacheMaxPageCount:General` | Général : « esm » + page + cache + maximum + nombre | 5000 | `Project76Profile.exe+805A580` |  |
| `uFakeStreamInstallETA:StreamInstall` | StreamInstall : « fake » + flux + installation + « eta » | 600 | `Project76Profile.exe+8059CE0` |  |
| [[uGridsToLoad\|uGridsToLoad:General]] | Général : grille + vers + chargement | 5 | `Project76Profile.exe+7FDAA90` |  |
| `uiMaxCoreDumps:Debug` | Test : I + maximum + « core » + « dumps » | 4 | `Project76Profile.exe+8100738` |  |
| `uiMaxStackRecursion:Debug` | Test : I + maximum + pile + « recursion » | 50 | `Project76Profile.exe+8100718` |  |
| `uiMaxTrackedBNetEvents:Debug` | Test : I + maximum + « tracked » + B + réseau + événement | 200 | `Project76Profile.exe+8034608` |  |
| `uImGuiHitDataMaxEntries:Debug` | Test : « im » + interface + coup reçu/donné + données + maximum + « entries » | 128 | `Project76Profile.exe+803BFA0` |  |
| `uImGuiRemotePort:Debug` | Test : « im » + interface + distant + « port » | 37441 | `Project76Profile.exe+8059F40` |  |
| `uLargeCleanCount:General` | Général : grand + nettoyage + nombre | 20 | `Project76Profile.exe+8175F50` |  |
| `uLargeThreshold:General` | Général : grand + seuil | 10000 | `Project76Profile.exe+8175FB0` |  |
| `uLightingLimitGpuMs:Perfs` | Perfs : éclairage + limite + « gpu » + millisecondes | 10 | `Project76Profile.exe+8038B98` |  |
| `uLineCountWrap:Debug` | Test : ligne + nombre + « wrap » | 34 | `Project76Profile.exe+8039BE0` |  |
| `uLockManagerUpdateRateMs:Papyrus` | Scripts : verrouillage/serrure + gestionnaire + mise à jour + taux/rythme + millisecondes | 2500 | `Project76Profile.exe+806A318` |  |
| `uMaterialCountLimit:Perfs` | Perfs : matériau + nombre + limite | 1000 | `Project76Profile.exe+8038B78` |  |
| `uMaximumDestructibleSwapPerFrame:General` | Général : maximum + destructible + échange + par + image | 10 | `Project76Profile.exe+7FD4AA0` |  |
| `uMedCleanCount:General` | Général : « med » + nettoyage + nombre | 10 | `Project76Profile.exe+8175F30` |  |
| `uMedThreshold:General` | Général : « med » + seuil | 2000 | `Project76Profile.exe+8175F90` |  |
| [[uPerfBudgetResultsDelay\|uPerfBudgetResultsDelay:Performance]] | Performance : performance + budget + résultats + délai | 30 | `Project76Profile.exe+812CE38` |  |
| `uPolyLimit:Perfs` | Perfs : « poly » + limite | 1500000 | `Project76Profile.exe+8038B38` |  |
| [[uPreattachedDetachCountdown\|uPreattachedDetachCountdown:General]] | Général : « preattached » + détacher + « countdown » | 1800 | `Project76Profile.exe+7FDA8A8` |  |
| `uPRTDisableCeiling:General` | Général : « prt » + désactiver + « ceiling » | 0 | `Project76Profile.exe+805AEF0` |  |
| [[uRunningLatentStacksTimeWarningThreshold\|uRunningLatentStacksTimeWarningThreshold:Papyrus]] | Scripts : course + « latent » + piles + temps + avertissement + seuil | 5000 | `Project76Profile.exe+806AD38` |  |
| `uRunningLatentStacksWarningThreshold:Papyrus` | Scripts : course + « latent » + piles + avertissement + seuil | 1000 | `Project76Profile.exe+806ACF8` |  |
| [[uRunningStacksTimeWarningThreshold\|uRunningStacksTimeWarningThreshold:Papyrus]] | Scripts : course + piles + temps + avertissement + seuil | 5000 | `Project76Profile.exe+806ACD8` |  |
| `uRunningStacksWarningThreshold:Papyrus` | Scripts : course + piles + avertissement + seuil | 200 | `Project76Profile.exe+806ACB8` |  |
| `uScreenshotFastDelayTimer:General` | Général : capture d'écran + rapide + délai + minuteur | 200 | `Project76Profile.exe+8049030` |  |
| `uScreenshotSlowDelayTimer:General` | Général : capture d'écran + lent + délai + minuteur | 5000 | `Project76Profile.exe+8049010` |  |
| `uSharedMemoryBufferSize:Debug` | Test : partagé + mémoire + mémoire tampon + taille | 13888 | `Project76Profile.exe+8100820` |  |
| [[uStackMemoryTimeWarningThreshold\|uStackMemoryTimeWarningThreshold:Papyrus]] | Scripts : pile + mémoire + temps + avertissement + seuil | 5000 | `Project76Profile.exe+806AD18` |  |
| `uStallCheckFrequencySec:Debug` | Test : « stall » + vérification + fréquence + secondes | 1 | `Project76Profile.exe+8100B48` |  |
| [[uStatsWarningFrequencyProdMs\|uStatsWarningFrequencyProdMs:Papyrus]] | Scripts : statistiques + avertissement + fréquence + « prod » + millisecondes | 60000 | `Project76Profile.exe+806AC38` |  |
| `uTextureMemoryLimit:Perfs` | Perfs : texture + mémoire + limite | 2000000000 | `Project76Profile.exe+8038B58` |  |
| [[uWaitingStacksTimeWarningThreshold\|uWaitingStacksTimeWarningThreshold:Papyrus]] | Scripts : attente + piles + temps + avertissement + seuil | 5000 | `Project76Profile.exe+806AC98` |  |
| `uWaitingStacksWarningThreshold:Papyrus` | Scripts : attente + piles + avertissement + seuil | 100 | `Project76Profile.exe+806AC78` |  |
