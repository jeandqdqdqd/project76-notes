---
type: "liste"
---
# Réglages - Réseau et serveur 01

Retour : [[Réglages - Réseau et serveur]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `bActorLookatDebug:NetworkMotion` | Mouvement en réseau, personnages, « Lookat ». Option : les tests (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8034FA8` |  |
| `bActorMovementSnapshotDebug:NetworkMotion` | Mouvement en réseau, personnages, déplacement, états envoyés par le réseau. Option : les tests (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804F9C0` |  |
| `bActorMovementSnapshotDebugEnableForAllActor:NetworkMotion` | Mouvement en réseau, personnages, déplacement, états envoyés par le réseau, tests, activation pour dans tous les cas. Option : les personnages (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804F9E0` |  |
| `bActorPathSnapshotDebug:NetworkMotion` | Mouvement en réseau, personnages, chemins, états envoyés par le réseau. Option : les tests (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804EB48` |  |
| `bAllowDisconnectPlayerFromMotionValidation:NetworkMotion` | Mouvement en réseau, déconnexion, joueur depuis déplacement. Autorise : vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037938` | Peut-être |
| `bAllowedToCorrectPlayer:NetworkMotion` | Mouvement en réseau. Option : le joueur avant « Correct » permis (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80377F8` | Peut-être |
| `bAllowRequestToJoinTeams` | Demande avant entrée. Autorise : l'équipe (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80285C0` |  |
| `bAlwaysDetectCheats:CheatDetection` | Détection de triche. Force : la triche (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805A000` |  |
| `bAlwaysSendCheatDetectionToServer:CheatDetection` | Détection de triche, envoi. Force : détection vers le serveur (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FCEB60` | Lié au serveur |
| `bAnimateDelayHealthBar:Client` | Client, vie, jauge. Option : délai des animations (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C180` |  |
| `bAutoJoin:Login` | Connexion. Fait automatiquement : entrée (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8041FA8` |  |
| `bAutomaticallySetConsoleTargetOnClients:Network` | Réseau, groupe automatique, console. Option : la cible sur ton jeu (client) (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8057BC0` | Peut-être |
| `bAutomaticallySetConsoleTargetOnServer:Network` | Réseau, groupe automatique, console. Option : la cible sur le serveur (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8057BA0` | Oui |
| `bAutoSignin:Login` | Connexion. Fait automatiquement : le compte (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8041F88` |  |
| `bBIEnabled:BIEvents` | Statistiques envoyées. Active : les mesures techniques (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE040` |  |
| `bCellNonRefrExtraTraces:Network` | Réseau, cellules (zones du monde) sans les objets placés. Option : les tests de ligne droite en plus (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804EF68` | Peut-être |
| `bCellNonRefrGlobalSpatial:Network` | Réseau, dans l'espace. Option : les cellules (zones du monde) sans les objets placés en général (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804EF48` |  |
| `bChallengeMenuSessionEnabled:BIEvents` | Statistiques envoyées, défis, menus. Active : la connexion (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE620` |  |
| `bChallengePassBoardInteractionEnabled:BIEvents` | Statistiques envoyées, défis, passe de calcul, tableau. Active : interaction (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE720` |  |
| `bChallengePassBoardSessionEnabled:BIEvents` | Statistiques envoyées, défis, passe de calcul, tableau. Active : la connexion (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE6E0` |  |
| `bClientCellStateChangeEnabled:BIEvents` | Statistiques envoyées, ton jeu (client), cellules (zones du monde). Active : écart d'état (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE2A0` |  |
| `bClientConsoleCommandEnabled:BIEvents` | Statistiques envoyées, ton jeu (client), console. Active : les ordres (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE820` |  |
| `bClientGraphicsSettingsEnabled:BIEvents` | Statistiques envoyées, ton jeu (client), carte graphique. Active : les réglages (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE1A0` |  |
| `bClientHardwareSpecificationEnabled:BIEvents` | Statistiques envoyées, ton jeu (client), matériel. Active : « Specification » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE160` |  |
| `bClientHitchingEnabled:BIEvents` | Statistiques envoyées, ton jeu (client). Active : les blocages du jeu (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE120` |  |
| `bClientLatencyEnabled:Platform` | Plateforme, ton jeu (client). Active : délai (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F4310` |  |
| `bClientPerformanceEnabled:BIEvents` | Statistiques envoyées, ton jeu (client). Active : les performances (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE0E0` |  |
| `bClientRegionStatsEnabled:BIEvents` | Statistiques envoyées, ton jeu (client), zone. Active : les statistiques (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE260` |  |
| `bClientShutdownEnabled:BIEvents` | Statistiques envoyées, ton jeu (client). Active : fermeture (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE220` |  |
| `bClientSNRNotificationEnabled:BIEvents` | Statistiques envoyées, ton jeu (client), « SNR ». Active : les notifications (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE760` |  |
| `bClientStartupEnabled:BIEvents` | Statistiques envoyées, ton jeu (client). Active : début (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE1E0` |  |
| `bDebugMeleeHitTiming:NetworkMotion` | Mouvement en réseau, au corps à corps. Teste : durée d'impact (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804F710` |  |
| `bDetectDuplicateGuidsOnSave:Server` | Serveur, détection. Option : identifiant des doubles sur les sauvegardes (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD7798` | Oui |
| `bDetectInvalidGuidCount:Server` | Serveur, détection, refus. Option : nombre d'identifiant (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD77B8` | Oui |
| `bDisableBoundsFade:QuickPlay` | Partie rapide. Désactive : atténuation de limite (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803EE88` |  |
| `bDisableRespawnDuringShutdown:QuickPlay` | Partie rapide, réapparition. Désactive : pendant fermeture (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803F250` | Peut-être |
| `bDistantSoundsEnabled:Client` | Client, de loin. Active : les sons (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804FBA8` |  |
| `bDownloadCatalogFromTitleStorage:Platform` | Plateforme, téléchargement, « Catalog » depuis le texte. Option : le stockage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8041AD0` |  |
| `bEnableBIHistoryTracking:BIEvents` | Statistiques envoyées, mesures techniques, historique. Active : suivi (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FCE860` |  |
| `bEnableBNetDebug:Platform` | Plateforme, réseau. Active : les tests, part de bleu (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F39A8` |  |
| `bEnableBNetSimulatedFailures:Platform` | Plateforme, réseau, simulation. Active : échec, part de bleu (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F39C8` |  |
| `bEnabledPlayerMotionValidator:NetworkMotion` | Mouvement en réseau, activation, joueur, déplacement. Option : vérification (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8037818` | Oui |
| `bEnableHitFrameControl:NetworkMotion` | Mouvement en réseau, impact, images. Active : les commandes (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8036B98` |  |
| `bEnableModuleRuns:CheatDetection` | Détection de triche, « Module ». Active : course (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804CC78` |  |
| `bEnableMTNetworkRecvJob:General` | Général, « MT », réseau, « Recv ». Active : les tâches de fond (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8057178` |  |
| `bEnablePingMonitor:NetworkMotion` | Mouvement en réseau, temps de réponse. Active : les mesures techniques (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F620` |  |
| `bEnableQuestAllowList:Server` | Serveur, quêtes, autorisation. Active : la liste (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8032DF8` | Oui |
| `bExtrapolation:NetworkMotion` | Mouvement en réseau : prévision (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816B990` |  |
| `bFO1MembershipUpsellEnabled:BIEvents` | Statistiques envoyées, « FO », compte. Active : les offres (n° 1) (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE5E0` |  |
| `bForceLoadIni:Platform` | Plateforme, chargement. Force : « Ini » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F4660` |  |
| `bForceNoUsernameForQuickAccount:Platform` | Plateforme. Force : sans « Username » pour le compte rapide (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80574A0` |  |
| `bForcePvPFFA:QuickPlay` | Partie rapide, « Pv ». Force : « PFFA » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803F210` | Peut-être |
| `bHideLoadingMenuUntilCharCustomizationDataSyncd:Network` | Réseau, chargement, menus avant les personnages, données personnalisés. Cache : synchronisation (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB28` |  |
| `bHideLoadingMenuUntilCharGenMovieStarts:Network` | Réseau, chargement, menus avant les personnages, création, vidéos. Cache : début (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB48` |  |
| `bHideLoadingMenuUntilClientSyncSky:Network` | Réseau, chargement, menus avant ton jeu (client), synchronisation. Cache : le ciel (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB88` |  |
| `bHideLoadingMenuUntilInventoryIsSyncd:Network` | Réseau, chargement, synchronisation. Cache : état des menus avant l'inventaire (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB08` |  |
| `bHideLoadingMenuUntilNetworkBaselinesComplete:Network` | Réseau, chargement, menus avant le réseau, « Baselines ». Cache : fin (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DAE8` |  |
| `bHideLoadingMenuUntilServerLoadsTargetArea:Network` | Réseau, chargement, menus avant le serveur, cible. Cache : la zone (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB68` | Lié au serveur |
| `bIgnoreCollisionCheck:NetworkMotion` | Mouvement en réseau, collisions. Ignore : vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80378D8` |  |
| `bIgnoreJumpCheck:NetworkMotion` | Mouvement en réseau, saut. Ignore : vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037918` |  |
| `bIgnoreSpeedCheck:NetworkMotion` | Mouvement en réseau, vérification. Ignore : vitesse (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80378F8` |  |
| `bIgnoreSupportCheck:NetworkMotion` | Mouvement en réseau, prise en charge. Ignore : vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80378B8` |  |
| `bLegacyClientInteractionFailure:General` | Général, ton jeu (client) ancien, interaction. Option : échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804ED10` |  |
| `bMMFullyConnectedEnabled:BIEvents` | Statistiques envoyées, liaison en entier. Active : multiplicateur (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE5A0` |  |
| `bMMInitializedConnectionEnabled:BIEvents` | Statistiques envoyées, préparation, connexion. Active : multiplicateur (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE560` |  |
| `bMMRequestCompleteEnabled:BIEvents` | Statistiques envoyées, demande, fin. Active : multiplicateur (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE520` |  |
| `bMMRequestOpenEnabled:BIEvents` | Statistiques envoyées, demande, ouverture. Active : multiplicateur (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE4E0` |  |
| `bMTXItemFavoritedEnabled:BIEvents` | Statistiques envoyées, boutique Atomic, objets. Active : les favoris (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE460` |  |
| `bMTXItemInspectedEnabled:BIEvents` | Statistiques envoyées, boutique Atomic, objets. Active : inspection (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE420` |  |
| `bMTXStorePurchaseEnabled:BIEvents` | Statistiques envoyées, boutique Atomic, commerce. Active : achat et vente (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE3A0` |  |
| `bMTXStoreSessionEnabled:BIEvents` | Statistiques envoyées, boutique Atomic, commerce. Active : la connexion (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE3E0` |  |
| `bNegativeSpeedMultiplier:NetworkMotion` | Mouvement en réseau. Option : multiplicateur de vitesse négative (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037898` | Peut-être |
| `bNetworkDestructiblesOnLoad:Server` | Serveur, réseau. Option : les objets destructibles sur chargement (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FE8CD0` | Oui |
| `bNetworkedActiveEffectsBeSpatial:Server` | Serveur, réseau, activation, dans l'espace demandé. Option : les effets (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804AF98` | Oui |
| `bPhotomodePhotoTakenEnabled:BIEvents` | Statistiques envoyées, mode photo. Active : ramassage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE320` |  |
| `bPhotomodeSessionEnabled:BIEvents` | Statistiques envoyées, mode photo. Active : la connexion (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE2E0` |  |
| `bPlatformEnabled:Platform` | Plateforme. Active : la plateforme (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F43B0` |  |
| `bPlayersStayAfterQuickplay:QuickPlay` | Partie rapide, joueur. Option : maintien après le jeu rapide (1 = oui, 0 = non) | 1 | `Project76Profile.exe+803F230` |  |
| `bQPSuppressUI:QuickPlay` | Partie rapide, jeu rapide, tir de couverture. Option : l'interface (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803F270` |  |
| `bRelinkAccount:Login` | Connexion, « Relink ». Option : le compte (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8042008` | Peut-être |
| `bRemoveDuplicateItems:Server` | Serveur, doubles. Supprime : les objets (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD7758` | Oui |
| `bRenderQuickplayBounds:QuickPlay` | Partie rapide, jeu rapide. Affiche : limite (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803F290` |  |
| `bSendHeadlessClientStats:StatsD` | StatsD, envoi, « Headless », ton jeu (client). Option : les statistiques (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8059DE0` | Peut-être |
| `bShouldBlockedListFailFriends:Platform` | Plateforme, parade, liste, échec. Option : les alliés (1 = oui, 0 = non) | 0 | `Project76Profile.exe+806BC70` |  |
| `bShouldInboundFriendRequestsListFailFriends:Platform` | Plateforme, à l'arrivée, alliés, demande, liste. Option : échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+806BC90` |  |
| `bShouldOutboundFriendRequestsListFailFriends:Platform` | Plateforme, au départ, alliés, demande, liste. Option : échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+806BCB0` |  |
| `bShowAllCampsWithShelterEntrance:Server` | Serveur, dans tous les cas, C.A.M.P. avec les abris. Affiche : entrée (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FCD470` | Oui |
| `bShowAllRefrDeja:Network` | Réseau, dans tous les cas, objets placés. Affiche : « Deja » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8034E88` |  |
| `bShowNetworkVisualizer:Network` | Réseau. Affiche : visibilité (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80571D8` |  |
| `bShowQuickplayScoreboard:QuickPlay` | Partie rapide, jeu rapide. Affiche : le tableau des scores (1 = oui, 0 = non) | 1 | `Project76Profile.exe+803F2B0` |  |
| `bSimulateCharServeFailures:Platform` | Plateforme, personnages, « Serve ». Simule : échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804F440` |  |
| `bSimulateNetDeleteFailure:Network` | Réseau, suppression. Simule : échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FE91E0` |  |
| `bSimulatePredictedValueFailure:Network` | Réseau, échec. Simule : valeur de prévision (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8056E68` |  |
| `bSplashSessionEnabled:BIEvents` | Statistiques envoyées, écran d'annonce. Active : la connexion (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE4A0` |  |
| `bSplitInventoryItemsWithGuids:Server` | Serveur, séparation, inventaire. Option : les objets avec identifiant (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD7778` | Oui |
| `bTACGraphicsEnabled:BIEvents` | Statistiques envoyées, test de toutes les zones. Active : la carte graphique (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE7A0` |  |
| `bTACStandardEnabled:BIEvents` | Statistiques envoyées. Active : le test de toutes les zones normal (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE7E0` |  |
| `bTESTGameDataWait:Bethesda.net` | Compte Bethesda.net, jeu. Vérifie : attente des données (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8047358` |  |
| `bUseBNET:Platform` | Plateforme. Utilise : « BNET » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F3988` |  |
| `bUseCellNonRefr:Network` | Réseau. Utilise : les cellules (zones du monde) sans les objets placés (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804EF28` |  |
| `bUseCellNonRefrACTI:Network` | Réseau, cellules (zones du monde) sans les objets placés. Utilise : « ACTI » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F138` |  |
| `bUseCellNonRefrCONT:Network` | Réseau, cellules (zones du monde) sans les objets placés. Utilise : « CONT » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F180` |  |
| `bUseCellNonRefrFLOR:Network` | Réseau, cellules (zones du monde) sans les objets placés. Utilise : « FLOR » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F278` |  |
| `bUseCellNonRefrIDLM:Network` | Réseau, cellules (zones du monde) sans les objets placés. Utilise : « IDLM » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F1F0` |  |
| `bUseCellNonRefrSTAT:Network` | Réseau, cellules (zones du monde) sans les objets placés. Utilise : les statistiques (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F2F8` |  |
| `bUseEncryption:Network` | Réseau. Utilise : « Encryption » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804DBF8` |  |
| `bUseRegionPingPostFix:Platform` | Plateforme, zone. Utilise : le temps de réponse après usure et réparation (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F4800` |  |
| `bUseSpatialPartition:Server` | Serveur, dans l'espace. Utilise : « Partition » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804DBD8` | Oui |
| `bValidateCanRun:NetworkMotion` | Mouvement en réseau, autorisation. Vérifie : course (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037878` | Peut-être |
| `bValidateCrippleAndKnockedDown:NetworkMotion` | Mouvement en réseau, vers le bas. Vérifie : les membres blessés et déséquilibre (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8037838` | Peut-être |
| `bValidateOverEncumber:NetworkMotion` | Mouvement en réseau. Vérifie : au-dessus de la surcharge (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037858` | Peut-être |
| `bWorkshopPurchaseEnabled:BIEvents` | Statistiques envoyées, atelier. Active : achat et vente (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE360` |  |
| `bWorldTeamInvitationSentEnabled:BIEvents` | Statistiques envoyées, monde, équipe, invitations. Active : envoi (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE660` |  |
| `bWorldTeamJoinEnabled:BIEvents` | Statistiques envoyées, monde, équipe. Active : entrée (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE6A0` |  |
| [[fActorDebugTextOffset\|fActorDebugTextOffset:NetworkMotion]] | Mouvement en réseau, personnages, tests : décalage du texte | 100 | `Project76Profile.exe+804F640` |  |
| `fAPIFailureRate:Platform` | Plateforme, « API » : rythme d'échec | 0 | `Project76Profile.exe+80F43D0` |  |
| `fBNetDelayRate:Platform` | Plateforme, réseau : rythme de délai, part de bleu | 0 | `Project76Profile.exe+80F3A08` |  |
| `fBNetFailureRate:Platform` | Plateforme, réseau : rythme d'échec, part de bleu | 0 | `Project76Profile.exe+80F39E8` |  |
| `fBNetMaxDelayMS:Platform` | Plateforme : délai maximum du réseau, part de bleu, en millisecondes | 0 | `Project76Profile.exe+80F3A48` |  |
| `fBNetMinDelayMS:Platform` | Plateforme : délai minimum du réseau, part de bleu, en millisecondes | 0 | `Project76Profile.exe+80F3A28` |  |
| [[fBoundaryBorderOffset\|fBoundaryBorderOffset:QuickPlay]] | Partie rapide, limite de la zone : décalage du bord | -30 | `Project76Profile.exe+803EF08` |  |
| `fBoundaryTerrainAdaptStep:QuickPlay` | Partie rapide, limite de la zone, terrain : étape d'adaptation | 256 | `Project76Profile.exe+803EEE8` |  |
| `fCommandRequestPickDistance` | Ordres, demande : distance de choix | 4000 | `Project76Profile.exe+7FFC088` |  |
| [[fDeadValidationSpeed\|fDeadValidationSpeed:NetworkMotion]] | Mouvement en réseau, mort : vitesse de vérification | 100 | `Project76Profile.exe+8037A38` |  |
| `fDisconnectDelay:Client` | Client, déconnexion : délai | 5 | `Project76Profile.exe+805A8E0` |  |
| `fDisconnectFallbackTimer:Client` | Client, déconnexion : minuteur d'échec | 10 | `Project76Profile.exe+805A900` |  |
| `fDistantSoundRefreshLoopingSoundCooldownSeconds:Server` | Serveur, de loin, sons, mise à jour : temps de repos de répétition, en secondes | 0.25 | `Project76Profile.exe+804FB68` | Oui |
| [[fDistantSoundTimeoutLoopingSoundSeconds\|fDistantSoundTimeoutLoopingSoundSeconds:Client]] | Client, de loin, répétition : délai avant abandon des sons, en secondes | 0.5 | `Project76Profile.exe+804FB88` |  |
| `fFriendListRequestTimeout:Platform` | Plateforme, alliés, liste : délai avant abandon de demande | 30 | `Project76Profile.exe+806BBB0` | Peut-être |
| [[fFriendListStaleSec\|fFriendListStaleSec:Platform]] | Plateforme, alliés : la liste ancienne, en secondes | 300 | `Project76Profile.exe+806BC50` |  |
| [[fFriendManagerBackoffRetryRate\|fFriendManagerBackoffRetryRate:Platform]] | Plateforme, alliés, gestion, attente avant un nouvel essai : rythme d'essais | 300 | `Project76Profile.exe+806BBF0` |  |
| `fFriendManagerRetryRate:Platform` | Plateforme, alliés, gestion : rythme d'essais | 30 | `Project76Profile.exe+806BBD0` |  |
| [[fHitAdvanceTime\|fHitAdvanceTime:NetworkMotion]] | Mouvement en réseau, impact : durée d'approche | 0.166 | `Project76Profile.exe+8036B78` |  |
| [[fJumpSpeedCheckToleranceFactor\|fJumpSpeedCheckToleranceFactor:NetworkMotion]] | Mouvement en réseau, saut, vitesse, vérification : coefficient de marge d'erreur | 1.5 | `Project76Profile.exe+8037A18` |  |
| `fMapCursorMoveAcceleration:Client` | Client, carte, curseur : accélération de déplacement | 27 | `Project76Profile.exe+80477E0` |  |
| `fMapCursorMoveSpeed:Client` | Client, carte, curseur : vitesse de déplacement | 10 | `Project76Profile.exe+80477C0` |  |
| `fMaxTolerantJumpHeight:NetworkMotion` | Mouvement en réseau, marge d'erreur : hauteur maximum de saut | 95 | `Project76Profile.exe+8037A98` |  |
| [[fPlatformNonresponsiveDisconnectDelayInSeconds]] | Plateforme, « Nonresponsive » : délai de séparation, en secondes | 60 | `Project76Profile.exe+80222C0` |  |
| `fPositionDirtyEpsilon:NetworkMotion` | Mouvement en réseau : marge d'erreur à revoir de position | 0.05 | `Project76Profile.exe+816C9F8` |  |
| [[fPunishAdjustmentRation\|fPunishAdjustmentRation:NetworkMotion]] | Mouvement en réseau, rations : correction de punition | 0.1 | `Project76Profile.exe+816A178` |  |
| [[fQPActivityBorderHeight\|fQPActivityBorderHeight:QuickPlay]] | Partie rapide, jeu rapide, activité : hauteur du bord | 2000 | `Project76Profile.exe+803EEA8` |  |
| `fQPSpawnPickerAutoSetRadiusScale:QuickPlay` | Partie rapide, jeu rapide, apparition, choix, groupe automatique : échelle de rayon | 0.95 | `Project76Profile.exe+803F3B8` |  |
| [[fReceivedTeamJoinRequestExpirationDelaySeconds]] | Réception, équipe, entrée, demande : délai de délai avant abandon, en secondes | 45 | `Project76Profile.exe+8027840` |  |
| [[fRegionAtCapacityTimeout\|fRegionAtCapacityTimeout:Platform]] | Plateforme : délai avant abandon de la zone sur limite | 10 | `Project76Profile.exe+80574C0` |  |
| [[fRewardAdjustmentRation\|fRewardAdjustmentRation:NetworkMotion]] | Mouvement en réseau, rations : correction des récompenses | 0.2 | `Project76Profile.exe+816A158` |  |
| `fRotationDirtyEpsilon:NetworkMotion` | Mouvement en réseau : marge d'erreur à revoir de rotation | 8.9e-05 | `Project76Profile.exe+816CA18` |  |
| [[fSentTeamJoinRequestExpirationDelaySeconds]] | Envoi, équipe, entrée, demande : délai de délai avant abandon, en secondes | 60 | `Project76Profile.exe+8027820` |  |
| `fServerDefaultPostTransportWindowSeconds` | Serveur : la fenêtre par défaut après le transport, en secondes | 15 | `Project76Profile.exe+801A270` | Oui |
| `fServerEventDefaultPostTransportWindowSeconds` | Serveur, événements après le transport : la fenêtre par défaut, en secondes | 5 | `Project76Profile.exe+801A2B0` | Oui |
| `fServerTransportNoMotionValidationWindowSeconds:NetworkMotion` | Mouvement en réseau, serveur, transport sans déplacement, vérification : la fenêtre, en secondes | 20 | `Project76Profile.exe+80379D8` | Oui |
| [[fSmoothInterpolationDistanceSquare\|fSmoothInterpolationDistanceSquare:NetworkMotion]] | Mouvement en réseau, adoucissement, carré : distance de transition douce | 2250000.0 | `Project76Profile.exe+8057E88` |  |
| `fSpeedCheckToleranceFactor:NetworkMotion` | Mouvement en réseau, vitesse, vérification : coefficient de marge d'erreur | 1.2 | `Project76Profile.exe+80379F8` |  |
| `fSupportValidationCastRadius:NetworkMotion` | Mouvement en réseau, prise en charge, vérification : rayon de lancement | 40 | `Project76Profile.exe+80379B8` | Oui |
| `fTimeToMaxCursorAcceleration:Client` | Client, durée : accélération maximum vers le curseur | 1.5 | `Project76Profile.exe+8047800` |  |
| `fValidationCastRadius:NetworkMotion` | Mouvement en réseau, vérification : rayon de lancement | 5 | `Project76Profile.exe+8037998` |  |
| `iAutoJoinBabylonFill:Login` | Connexion, entrée automatique, Nuclear Winter : remplissage | 0 | `Project76Profile.exe+8041FE8` |  |
| `iAutoJoinBabylonMode:Login` | Connexion, entrée automatique : mode de Nuclear Winter | 0 | `Project76Profile.exe+8041FC8` |  |
| `iBIEventBulkSendRateMS:BIEvents` | Statistiques envoyées, mesures techniques, événements, en gros : rythme d'envoi, en millisecondes | 30000 | `Project76Profile.exe+7FCE0C0` |  |
| `iChallengeMenuSessionFrequencyMS:BIEvents` | Statistiques envoyées, défis, menus : rythme de la connexion, en millisecondes | 0 | `Project76Profile.exe+7FCE640` |  |
| `iChallengePassBoardInteractionFrequencyMS:BIEvents` | Statistiques envoyées, défis, passe de calcul, tableau : rythme d'interaction, en millisecondes | 0 | `Project76Profile.exe+7FCE740` |  |
| `iChallengePassBoardSessionFrequencyMS:BIEvents` | Statistiques envoyées, défis, passe de calcul, tableau : rythme de la connexion, en millisecondes | 0 | `Project76Profile.exe+7FCE700` |  |
| `iClientCellStateChangeFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client), cellules (zones du monde), état : rythme d'écart, en millisecondes | 0 | `Project76Profile.exe+7FCE2C0` |  |
| `iClientConsoleCommandFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client), console : rythme des ordres, en millisecondes | 0 | `Project76Profile.exe+7FCE840` |  |
| `iClientGraphicsSettingsFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client), carte graphique : rythme des réglages, en millisecondes | 60000 | `Project76Profile.exe+7FCE1C0` |  |
| `iClientHardwareSpecificationFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client), matériel : rythme de « Specification », en millisecondes | 0 | `Project76Profile.exe+7FCE180` |  |
| `iClientHitchingFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client) : rythme des blocages du jeu, en millisecondes | 60000 | `Project76Profile.exe+7FCE140` |  |
| `iClientPerformanceFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client) : rythme des performances, en millisecondes | 60000 | `Project76Profile.exe+7FCE100` |  |
| `iClientRegionStatsFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client), zone : rythme des statistiques, en millisecondes | 0 | `Project76Profile.exe+7FCE280` |  |
| `iClientShutdownFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client) : rythme de fermeture, en millisecondes | 0 | `Project76Profile.exe+7FCE240` |  |
| `iClientSNRNotificationFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client), « SNR » : rythme des notifications, en millisecondes | 0 | `Project76Profile.exe+7FCE780` |  |
| `iClientStartupFrequencyMS:BIEvents` | Statistiques envoyées, ton jeu (client) : rythme de début, en millisecondes | 0 | `Project76Profile.exe+7FCE200` |  |
| `iCraftingRequestTimeOutInSeconds:Client` | Client, fabrication : délai avant abandon de demande, en secondes | 6 | `Project76Profile.exe+805DE48` | Peut-être |
| `iDefaultClientPort:Network` | Réseau, ton jeu (client) : l'adresse réseau par défaut | -1 | `Project76Profile.exe+804DCD8` |  |
| `iDefaultConnectPort:Network` | Réseau, liaison : l'adresse réseau par défaut | 3000 | `Project76Profile.exe+804DD18` |  |
| `iDefaultRequestTimeoutInMs:DownloadManager` | DownloadManager : délai avant abandon par défaut de demande, en millisecondes | 0 | `Project76Profile.exe+8056A80` |  |
| `iDefaultServerPort:Network` | Réseau, serveur : l'adresse réseau par défaut | 3000 | `Project76Profile.exe+804DC38` | Lié au serveur |
| [[iEnableEventLogging\|iEnableEventLogging:Bethesda.net]] | Compte Bethesda.net, activation, événements : le journal technique | -1 | `Project76Profile.exe+80F3E18` |  |
| `iEnableMFA:Bethesda.net` | Compte Bethesda.net, activation : « MFA » | 1 | `Project76Profile.exe+80F3E38` | Peut-être |
| [[iEntitlementsPlatformId\|iEntitlementsPlatformId:Bethesda.net]] | Compte Bethesda.net, contenus débloqués : identifiant de la plateforme | 0 | `Project76Profile.exe+80F3DD8` |  |
| [[iEntitlementsProductId\|iEntitlementsProductId:Bethesda.net]] | Compte Bethesda.net, contenus débloqués : identifiant de la production | 0 | `Project76Profile.exe+80F3DB8` |  |
| `iFO1MembershipUpsellFrequencyMS:BIEvents` | Statistiques envoyées, « FO », compte : rythme des offres (n° 1), en millisecondes | 0 | `Project76Profile.exe+7FCE600` |  |
| `iMMFullyConnectedFrequencyMS:BIEvents` | Statistiques envoyées, multiplicateur : rythme de liaison en entier, en millisecondes | 0 | `Project76Profile.exe+7FCE5C0` |  |
| `iMMInitializedConnectionFrequencyMS:BIEvents` | Statistiques envoyées, multiplicateur, préparation : rythme de la connexion, en millisecondes | 0 | `Project76Profile.exe+7FCE580` |  |
| `iMMRequestCompleteFrequencyMS:BIEvents` | Statistiques envoyées, multiplicateur, demande : rythme de fin, en millisecondes | 0 | `Project76Profile.exe+7FCE540` |  |
| `iMMRequestOpenFrequencyMS:BIEvents` | Statistiques envoyées, multiplicateur, demande : rythme d'ouverture, en millisecondes | 0 | `Project76Profile.exe+7FCE500` |  |
| `iMotdProductId:Bethesda.net` | Compte Bethesda.net, message du jour : identifiant de la production | 0 | `Project76Profile.exe+80F3DF8` | Peut-être |
| `iMTXItemFavoritedFrequencyMS:BIEvents` | Statistiques envoyées, boutique Atomic, objets : rythme des favoris, en millisecondes | 0 | `Project76Profile.exe+7FCE480` |  |
| `iMTXItemInspectedFrequencyMS:BIEvents` | Statistiques envoyées, boutique Atomic, objets : rythme d'inspection, en millisecondes | 0 | `Project76Profile.exe+7FCE440` |  |
| `iMTXStorePurchaseFrequencyMS:BIEvents` | Statistiques envoyées, boutique Atomic, commerce : rythme d'achat et vente, en millisecondes | 0 | `Project76Profile.exe+7FCE3C0` |  |
| `iMTXStoreSessionFrequencyMS:BIEvents` | Statistiques envoyées, boutique Atomic, commerce : rythme de la connexion, en millisecondes | 0 | `Project76Profile.exe+7FCE400` |  |
| `iPendingInteractionRequestTimeOutInSeconds:Client` | Client, interaction en attente : délai avant abandon de demande, en secondes | 30 | `Project76Profile.exe+805DE68` |  |
| `iPendingInteractionShowWaitingMessage:Client` | Client, interaction en attente, texte : attente d'affichage | 10 | `Project76Profile.exe+805DE88` |  |
| `iPhotomodePhotoTakenFrequencyMS:BIEvents` | Statistiques envoyées, mode photo : rythme de ramassage, en millisecondes | 0 | `Project76Profile.exe+7FCE340` |  |
| `iPhotomodeSessionFrequencyMS:BIEvents` | Statistiques envoyées, mode photo : rythme de la connexion, en millisecondes | 0 | `Project76Profile.exe+7FCE300` |  |
| `iRequestTimeOutOnPushyDropMS:Platform` | Plateforme, objets lâchés : délai avant abandon de demande sur « Pushy », en millisecondes | 30000 | `Project76Profile.exe+80574E0` |  |
| `iSplashSessionFrequencyMS:BIEvents` | Statistiques envoyées, écran d'annonce : rythme de la connexion, en millisecondes | 0 | `Project76Profile.exe+7FCE4C0` |  |
| `iTACGraphicsFrequencyMS:BIEvents` | Statistiques envoyées, test de toutes les zones : rythme de la carte graphique, en millisecondes | 0 | `Project76Profile.exe+7FCE7C0` |  |
| `iTACStandardFrequencyMS:BIEvents` | Statistiques envoyées : rythme normal du test de toutes les zones, en millisecondes | 0 | `Project76Profile.exe+7FCE800` |  |
| `iWorkshopPurchaseFrequencyMS:BIEvents` | Statistiques envoyées, atelier : rythme d'achat et vente, en millisecondes | 0 | `Project76Profile.exe+7FCE380` |  |
| `iWorldTeamInvitationSentFrequencyMS:BIEvents` | Statistiques envoyées, monde, équipe, invitations : rythme d'envoi, en millisecondes | 0 | `Project76Profile.exe+7FCE680` |  |
