---
type: "liste"
---
# Réglages - Réseau et serveur 01

Retour : [[Réglages - Réseau et serveur]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `bActorLookatDebug:NetworkMotion` | Mouvement en réseau : personnage + « lookat » + test/débogage (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8034FA8` |  |
| `bActorMovementSnapshotDebug:NetworkMotion` | Mouvement en réseau : personnage + mouvement + état envoyé au réseau + test/débogage (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804F9C0` |  |
| `bActorMovementSnapshotDebugEnableForAllActor:NetworkMotion` | Mouvement en réseau : personnage + mouvement + état envoyé au réseau + test/débogage + activer + pour + tout (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804F9E0` |  |
| `bActorPathSnapshotDebug:NetworkMotion` | Mouvement en réseau : personnage + chemin + état envoyé au réseau + test/débogage (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804EB48` |  |
| `bAllowDisconnectPlayerFromMotionValidation:NetworkMotion` | Mouvement en réseau : autoriser + déconnexion + joueur + depuis + mouvement + validation (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037938` | Peut-être |
| `bAllowedToCorrectPlayer:NetworkMotion` | Mouvement en réseau : autorisé + vers + « correct » + joueur (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80377F8` | Peut-être |
| `bAllowRequestToJoinTeams` | autoriser + demande + vers + rejoindre + équipe (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80285C0` |  |
| `bAlwaysDetectCheats:CheatDetection` | Détection de triche : toujours + détection + « cheats » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805A000` |  |
| `bAlwaysSendCheatDetectionToServer:CheatDetection` | Détection de triche : toujours + « send » + « cheat » + détection + vers + serveur (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FCEB60` | Lié au serveur |
| `bAnimateDelayHealthBar:Client` | Client : animation + délai + vie + barre (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805C180` |  |
| `bAutoJoin:Login` | Connexion : automatique + rejoindre (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8041FA8` |  |
| `bAutomaticallySetConsoleTargetOnClients:Network` | Réseau : « automatically » + définir + console + cible + actif/sur + client (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8057BC0` | Peut-être |
| `bAutomaticallySetConsoleTargetOnServer:Network` | Réseau : « automatically » + définir + console + cible + actif/sur + serveur (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8057BA0` | Oui |
| `bAutoSignin:Login` | Connexion : automatique + « signin » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8041F88` |  |
| `bBIEnabled:BIEvents` | Statistiques envoyées : « bi » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE040` |  |
| `bCellNonRefrExtraTraces:Network` | Réseau : cellule du monde + non + objet placé + supplémentaire + « traces » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804EF68` | Peut-être |
| `bCellNonRefrGlobalSpatial:Network` | Réseau : cellule du monde + non + objet placé + global + « spatial » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804EF48` |  |
| `bChallengeMenuSessionEnabled:BIEvents` | Statistiques envoyées : défi + menu + session + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE620` |  |
| `bChallengePassBoardInteractionEnabled:BIEvents` | Statistiques envoyées : défi + passe + « board » + interaction + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE720` |  |
| `bChallengePassBoardSessionEnabled:BIEvents` | Statistiques envoyées : défi + passe + « board » + session + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE6E0` |  |
| `bClientCellStateChangeEnabled:BIEvents` | Statistiques envoyées : client + cellule du monde + état + changement + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE2A0` |  |
| `bClientConsoleCommandEnabled:BIEvents` | Statistiques envoyées : client + console + commande + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE820` |  |
| `bClientGraphicsSettingsEnabled:BIEvents` | Statistiques envoyées : client + « graphics » + réglages + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE1A0` |  |
| `bClientHardwareSpecificationEnabled:BIEvents` | Statistiques envoyées : client + « hardware » + « specification » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE160` |  |
| `bClientHitchingEnabled:BIEvents` | Statistiques envoyées : client + « hitching » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE120` |  |
| `bClientLatencyEnabled:Platform` | Plateforme : client + « latency » + activé (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F4310` |  |
| `bClientPerformanceEnabled:BIEvents` | Statistiques envoyées : client + « performance » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE0E0` |  |
| `bClientRegionStatsEnabled:BIEvents` | Statistiques envoyées : client + région + statistiques + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE260` |  |
| `bClientShutdownEnabled:BIEvents` | Statistiques envoyées : client + arrêt + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE220` |  |
| `bClientSNRNotificationEnabled:BIEvents` | Statistiques envoyées : client + « snr » + notification + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE760` |  |
| `bClientStartupEnabled:BIEvents` | Statistiques envoyées : client + « startup » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE1E0` |  |
| `bDebugMeleeHitTiming:NetworkMotion` | Mouvement en réseau : test/débogage + corps à corps + coup reçu/donné + durée (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804F710` |  |
| `bDetectDuplicateGuidsOnSave:Server` | Serveur : détection + copie + « guids » + actif/sur + sauvegarde (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD7798` | Oui |
| `bDetectInvalidGuidCount:Server` | Serveur : détection + non valable + « guid » + nombre (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD77B8` | Oui |
| `bDisableBoundsFade:QuickPlay` | Partie rapide : désactiver + limites + fondu (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803EE88` |  |
| `bDisableRespawnDuringShutdown:QuickPlay` | Partie rapide : désactiver + réapparition + pendant + arrêt (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803F250` | Peut-être |
| `bDistantSoundsEnabled:Client` | Client : lointain + son + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804FBA8` |  |
| `bDownloadCatalogFromTitleStorage:Platform` | Plateforme : téléchargement + « catalog » + depuis + titre + « storage » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8041AD0` |  |
| `bEnableBIHistoryTracking:BIEvents` | Statistiques envoyées : activer + « bi » + historique + suivi (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FCE860` |  |
| `bEnableBNetDebug:Platform` | Plateforme : activer + B + réseau + test/débogage (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F39A8` |  |
| `bEnableBNetSimulatedFailures:Platform` | Plateforme : activer + B + réseau + « simulated » + échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F39C8` |  |
| `bEnabledPlayerMotionValidator:NetworkMotion` | Mouvement en réseau : activé + joueur + mouvement + « validator » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8037818` | Oui |
| `bEnableHitFrameControl:NetworkMotion` | Mouvement en réseau : activer + coup reçu/donné + image + contrôle (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8036B98` |  |
| `bEnableModuleRuns:CheatDetection` | Détection de triche : activer + « module » + course (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804CC78` |  |
| `bEnableMTNetworkRecvJob:General` | Général : activer + « mt » + réseau + « recv » + « job » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8057178` |  |
| `bEnablePingMonitor:NetworkMotion` | Mouvement en réseau : activer + signal/latence + « monitor » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F620` |  |
| `bEnableQuestAllowList:Server` | Serveur : activer + quête + autoriser + liste (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8032DF8` | Oui |
| `bExtrapolation:NetworkMotion` | Mouvement en réseau : « extrapolation » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+816B990` |  |
| `bFO1MembershipUpsellEnabled:BIEvents` | Statistiques envoyées : « fo » + 1 + « membership » + « upsell » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE5E0` |  |
| `bForceLoadIni:Platform` | Plateforme : force + chargement + « ini » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80F4660` |  |
| `bForceNoUsernameForQuickAccount:Platform` | Plateforme : force + sans + « username » + pour + rapide + « account » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80574A0` |  |
| `bForcePvPFFA:QuickPlay` | Partie rapide : force + « pv » + « pffa » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803F210` | Peut-être |
| `bHideLoadingMenuUntilCharCustomizationDataSyncd:Network` | Réseau : cacher + chargement + menu + jusqu'à + personnage + « customization » + données + « syncd » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB28` |  |
| `bHideLoadingMenuUntilCharGenMovieStarts:Network` | Réseau : cacher + chargement + menu + jusqu'à + personnage + génération + « movie » + début (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB48` |  |
| `bHideLoadingMenuUntilClientSyncSky:Network` | Réseau : cacher + chargement + menu + jusqu'à + client + synchronisation + ciel (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB88` |  |
| `bHideLoadingMenuUntilInventoryIsSyncd:Network` | Réseau : cacher + chargement + menu + jusqu'à + inventaire + est + « syncd » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB08` |  |
| `bHideLoadingMenuUntilNetworkBaselinesComplete:Network` | Réseau : cacher + chargement + menu + jusqu'à + réseau + « baselines » + terminé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DAE8` |  |
| `bHideLoadingMenuUntilServerLoadsTargetArea:Network` | Réseau : cacher + chargement + menu + jusqu'à + serveur + cible + zone (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DB68` | Lié au serveur |
| `bIgnoreCollisionCheck:NetworkMotion` | Mouvement en réseau : ignorer + collision + vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80378D8` |  |
| `bIgnoreJumpCheck:NetworkMotion` | Mouvement en réseau : ignorer + saut + vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037918` |  |
| `bIgnoreSpeedCheck:NetworkMotion` | Mouvement en réseau : ignorer + vitesse + vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80378F8` |  |
| `bIgnoreSupportCheck:NetworkMotion` | Mouvement en réseau : ignorer + « support » + vérification (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80378B8` |  |
| `bLegacyClientInteractionFailure:General` | Général : « legacy » + client + interaction + échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804ED10` |  |
| `bMMFullyConnectedEnabled:BIEvents` | Statistiques envoyées : « mm » + « fully » + « connected » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE5A0` |  |
| `bMMInitializedConnectionEnabled:BIEvents` | Statistiques envoyées : « mm » + « initialized » + connexion + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE560` |  |
| `bMMRequestCompleteEnabled:BIEvents` | Statistiques envoyées : « mm » + demande + terminé + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE520` |  |
| `bMMRequestOpenEnabled:BIEvents` | Statistiques envoyées : « mm » + demande + ouvrir + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE4E0` |  |
| `bMTXItemFavoritedEnabled:BIEvents` | Statistiques envoyées : « mtx » + objet + « favorited » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE460` |  |
| `bMTXItemInspectedEnabled:BIEvents` | Statistiques envoyées : « mtx » + objet + « inspected » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE420` |  |
| `bMTXStorePurchaseEnabled:BIEvents` | Statistiques envoyées : « mtx » + boutique + achat + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE3A0` |  |
| `bMTXStoreSessionEnabled:BIEvents` | Statistiques envoyées : « mtx » + boutique + session + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE3E0` |  |
| `bNegativeSpeedMultiplier:NetworkMotion` | Mouvement en réseau : « negative » + vitesse + multiplicateur (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037898` | Peut-être |
| `bNetworkDestructiblesOnLoad:Server` | Serveur : réseau + destructible + actif/sur + chargement (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FE8CD0` | Oui |
| `bNetworkedActiveEffectsBeSpatial:Server` | Serveur : « networked » + actif + effets + « be » + « spatial » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804AF98` | Oui |
| `bPhotomodePhotoTakenEnabled:BIEvents` | Statistiques envoyées : mode photo + photo + reçu + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE320` |  |
| `bPhotomodeSessionEnabled:BIEvents` | Statistiques envoyées : mode photo + session + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE2E0` |  |
| `bPlatformEnabled:Platform` | Plateforme : plateforme + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F43B0` |  |
| `bPlayersStayAfterQuickplay:QuickPlay` | Partie rapide : joueurs + rester + après + partie rapide (1 = oui, 0 = non) | 1 | `Project76Profile.exe+803F230` |  |
| `bQPSuppressUI:QuickPlay` | Partie rapide : « qp » + « suppress » + interface (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803F270` |  |
| `bRelinkAccount:Login` | Connexion : « relink » + « account » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8042008` | Peut-être |
| `bRemoveDuplicateItems:Server` | Serveur : retirer + copie + objets (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD7758` | Oui |
| `bRenderQuickplayBounds:QuickPlay` | Partie rapide : rendu graphique + partie rapide + limites (1 = oui, 0 = non) | 0 | `Project76Profile.exe+803F290` |  |
| `bSendHeadlessClientStats:StatsD` | StatsD : « send » + « headless » + client + statistiques (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8059DE0` | Peut-être |
| `bShouldBlockedListFailFriends:Platform` | Plateforme : doit + bloqué + liste + échec + ami (1 = oui, 0 = non) | 0 | `Project76Profile.exe+806BC70` |  |
| `bShouldInboundFriendRequestsListFailFriends:Platform` | Plateforme : doit + « inbound » + ami + demandes + liste + échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+806BC90` |  |
| `bShouldOutboundFriendRequestsListFailFriends:Platform` | Plateforme : doit + « outbound » + ami + demandes + liste + échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+806BCB0` |  |
| `bShowAllCampsWithShelterEntrance:Server` | Serveur : afficher + tout + C.A.M.P. + avec + « shelter » + « entrance » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FCD470` | Oui |
| `bShowAllRefrDeja:Network` | Réseau : afficher + tout + objet placé + « deja » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8034E88` |  |
| `bShowNetworkVisualizer:Network` | Réseau : afficher + réseau + « visualizer » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+80571D8` |  |
| `bShowQuickplayScoreboard:QuickPlay` | Partie rapide : afficher + partie rapide + « scoreboard » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+803F2B0` |  |
| `bSimulateCharServeFailures:Platform` | Plateforme : « simulate » + personnage + « serve » + échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+804F440` |  |
| `bSimulateNetDeleteFailure:Network` | Réseau : « simulate » + réseau + supprimer + échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FE91E0` |  |
| `bSimulatePredictedValueFailure:Network` | Réseau : « simulate » + « predicted » + valeur + échec (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8056E68` |  |
| `bSplashSessionEnabled:BIEvents` | Statistiques envoyées : éclaboussure + session + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE4A0` |  |
| `bSplitInventoryItemsWithGuids:Server` | Serveur : division + inventaire + objets + avec + « guids » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+7FD7778` | Oui |
| `bTACGraphicsEnabled:BIEvents` | Statistiques envoyées : « tac » + « graphics » + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE7A0` |  |
| `bTACStandardEnabled:BIEvents` | Statistiques envoyées : « tac » + standard + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE7E0` |  |
| `bTESTGameDataWait:Bethesda.net` | Compte Bethesda.net : test + jeu + données + attente (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8047358` |  |
| `bUseBNET:Platform` | Plateforme : utilisation + « bnet » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F3988` |  |
| `bUseCellNonRefr:Network` | Réseau : utilisation + cellule du monde + non + objet placé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804EF28` |  |
| `bUseCellNonRefrACTI:Network` | Réseau : utilisation + cellule du monde + non + objet placé + « acti » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F138` |  |
| `bUseCellNonRefrCONT:Network` | Réseau : utilisation + cellule du monde + non + objet placé + « cont » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F180` |  |
| `bUseCellNonRefrFLOR:Network` | Réseau : utilisation + cellule du monde + non + objet placé + « flor » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F278` |  |
| `bUseCellNonRefrIDLM:Network` | Réseau : utilisation + cellule du monde + non + objet placé + « idlm » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F1F0` |  |
| `bUseCellNonRefrSTAT:Network` | Réseau : utilisation + cellule du monde + non + objet placé + statistique (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804F2F8` |  |
| `bUseEncryption:Network` | Réseau : utilisation + « encryption » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804DBF8` |  |
| `bUseRegionPingPostFix:Platform` | Plateforme : utilisation + région + signal/latence + après + corriger (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80F4800` |  |
| `bUseSpatialPartition:Server` | Serveur : utilisation + « spatial » + « partition » (1 = oui, 0 = non) | 1 | `Project76Profile.exe+804DBD8` | Oui |
| `bValidateCanRun:NetworkMotion` | Mouvement en réseau : « validate » + peut + course (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037878` | Peut-être |
| `bValidateCrippleAndKnockedDown:NetworkMotion` | Mouvement en réseau : « validate » + estropier + et + « knocked » + bas (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8037838` | Peut-être |
| `bValidateOverEncumber:NetworkMotion` | Mouvement en réseau : « validate » + dépassement/au-dessus + « encumber » (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8037858` | Peut-être |
| `bWorkshopPurchaseEnabled:BIEvents` | Statistiques envoyées : atelier + achat + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE360` |  |
| `bWorldTeamInvitationSentEnabled:BIEvents` | Statistiques envoyées : monde + équipe + « invitation » + envoyé + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE660` |  |
| `bWorldTeamJoinEnabled:BIEvents` | Statistiques envoyées : monde + équipe + rejoindre + activé (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FCE6A0` |  |
| [[fActorDebugTextOffset\|fActorDebugTextOffset:NetworkMotion]] | Mouvement en réseau : personnage + test/débogage + texte + décalage | 100 | `Project76Profile.exe+804F640` |  |
| `fAPIFailureRate:Platform` | Plateforme : « api » + échec + taux/rythme | 0 | `Project76Profile.exe+80F43D0` |  |
| `fBNetDelayRate:Platform` | Plateforme : B + réseau + délai + taux/rythme | 0 | `Project76Profile.exe+80F3A08` |  |
| `fBNetFailureRate:Platform` | Plateforme : B + réseau + échec + taux/rythme | 0 | `Project76Profile.exe+80F39E8` |  |
| `fBNetMaxDelayMS:Platform` | Plateforme : B + réseau + maximum + délai + millisecondes | 0 | `Project76Profile.exe+80F3A48` |  |
| `fBNetMinDelayMS:Platform` | Plateforme : B + réseau + minimum + délai + millisecondes | 0 | `Project76Profile.exe+80F3A28` |  |
| [[fBoundaryBorderOffset\|fBoundaryBorderOffset:QuickPlay]] | Partie rapide : limite + bordure + décalage | -30 | `Project76Profile.exe+803EF08` |  |
| `fBoundaryTerrainAdaptStep:QuickPlay` | Partie rapide : limite + terrain + « adapt » + pas/étape | 256 | `Project76Profile.exe+803EEE8` |  |
| `fCommandRequestPickDistance` | commande + demande + choix + distance | 4000 | `Project76Profile.exe+7FFC088` |  |
| [[fDeadValidationSpeed\|fDeadValidationSpeed:NetworkMotion]] | Mouvement en réseau : mort + validation + vitesse | 100 | `Project76Profile.exe+8037A38` |  |
| `fDisconnectDelay:Client` | Client : déconnexion + délai | 5 | `Project76Profile.exe+805A8E0` |  |
| `fDisconnectFallbackTimer:Client` | Client : déconnexion + repli + minuteur | 10 | `Project76Profile.exe+805A900` |  |
| `fDistantSoundRefreshLoopingSoundCooldownSeconds:Server` | Serveur : lointain + son + actualiser + « looping » + temps de recharge + secondes | 0.25 | `Project76Profile.exe+804FB68` | Oui |
| [[fDistantSoundTimeoutLoopingSoundSeconds\|fDistantSoundTimeoutLoopingSoundSeconds:Client]] | Client : lointain + son + délai dépassé + « looping » + secondes | 0.5 | `Project76Profile.exe+804FB88` |  |
| `fFriendListRequestTimeout:Platform` | Plateforme : ami + liste + demande + délai dépassé | 30 | `Project76Profile.exe+806BBB0` | Peut-être |
| [[fFriendListStaleSec\|fFriendListStaleSec:Platform]] | Plateforme : ami + liste + « stale » + secondes | 300 | `Project76Profile.exe+806BC50` |  |
| [[fFriendManagerBackoffRetryRate\|fFriendManagerBackoffRetryRate:Platform]] | Plateforme : ami + gestionnaire + « backoff » + réessayer + taux/rythme | 300 | `Project76Profile.exe+806BBF0` |  |
| `fFriendManagerRetryRate:Platform` | Plateforme : ami + gestionnaire + réessayer + taux/rythme | 30 | `Project76Profile.exe+806BBD0` |  |
| [[fHitAdvanceTime\|fHitAdvanceTime:NetworkMotion]] | Mouvement en réseau : coup reçu/donné + avancer + temps | 0.166 | `Project76Profile.exe+8036B78` |  |
| [[fJumpSpeedCheckToleranceFactor\|fJumpSpeedCheckToleranceFactor:NetworkMotion]] | Mouvement en réseau : saut + vitesse + vérification + tolérance + facteur | 1.5 | `Project76Profile.exe+8037A18` |  |
| `fMapCursorMoveAcceleration:Client` | Client : carte + curseur + déplacer + accélération | 27 | `Project76Profile.exe+80477E0` |  |
| `fMapCursorMoveSpeed:Client` | Client : carte + curseur + déplacer + vitesse | 10 | `Project76Profile.exe+80477C0` |  |
| `fMaxTolerantJumpHeight:NetworkMotion` | Mouvement en réseau : maximum + « tolerant » + saut + hauteur | 95 | `Project76Profile.exe+8037A98` |  |
| [[fPlatformNonresponsiveDisconnectDelayInSeconds]] | plateforme + « nonresponsive » + déconnexion + délai + dans + secondes | 60 | `Project76Profile.exe+80222C0` |  |
| `fPositionDirtyEpsilon:NetworkMotion` | Mouvement en réseau : position + « dirty » + « epsilon » | 0.05 | `Project76Profile.exe+816C9F8` |  |
| [[fPunishAdjustmentRation\|fPunishAdjustmentRation:NetworkMotion]] | Mouvement en réseau : « punish » + ajustement + « ration » | 0.1 | `Project76Profile.exe+816A178` |  |
| [[fQPActivityBorderHeight\|fQPActivityBorderHeight:QuickPlay]] | Partie rapide : « qp » + « activity » + bordure + hauteur | 2000 | `Project76Profile.exe+803EEA8` |  |
| `fQPSpawnPickerAutoSetRadiusScale:QuickPlay` | Partie rapide : « qp » + apparition + « picker » + automatique + définir + rayon + échelle | 0.95 | `Project76Profile.exe+803F3B8` |  |
| [[fReceivedTeamJoinRequestExpirationDelaySeconds]] | « received » + équipe + rejoindre + demande + expiration + délai + secondes | 45 | `Project76Profile.exe+8027840` |  |
| [[fRegionAtCapacityTimeout\|fRegionAtCapacityTimeout:Platform]] | Plateforme : région + à + capacité + délai dépassé | 10 | `Project76Profile.exe+80574C0` |  |
| [[fRewardAdjustmentRation\|fRewardAdjustmentRation:NetworkMotion]] | Mouvement en réseau : récompense + ajustement + « ration » | 0.2 | `Project76Profile.exe+816A158` |  |
| `fRotationDirtyEpsilon:NetworkMotion` | Mouvement en réseau : rotation + « dirty » + « epsilon » | 8.9e-05 | `Project76Profile.exe+816CA18` |  |
| [[fSentTeamJoinRequestExpirationDelaySeconds]] | envoyé + équipe + rejoindre + demande + expiration + délai + secondes | 60 | `Project76Profile.exe+8027820` |  |
| `fServerDefaultPostTransportWindowSeconds` | serveur + par défaut + après + transport + fenêtre + secondes | 15 | `Project76Profile.exe+801A270` | Oui |
| `fServerEventDefaultPostTransportWindowSeconds` | serveur + événement + par défaut + après + transport + fenêtre + secondes | 5 | `Project76Profile.exe+801A2B0` | Oui |
| `fServerTransportNoMotionValidationWindowSeconds:NetworkMotion` | Mouvement en réseau : serveur + transport + sans + mouvement + validation + fenêtre + secondes | 20 | `Project76Profile.exe+80379D8` | Oui |
| [[fSmoothInterpolationDistanceSquare\|fSmoothInterpolationDistanceSquare:NetworkMotion]] | Mouvement en réseau : « smooth » + interpolation + distance + « square » | 2250000.0 | `Project76Profile.exe+8057E88` |  |
| `fSpeedCheckToleranceFactor:NetworkMotion` | Mouvement en réseau : vitesse + vérification + tolérance + facteur | 1.2 | `Project76Profile.exe+80379F8` |  |
| `fSupportValidationCastRadius:NetworkMotion` | Mouvement en réseau : « support » + validation + lancer + rayon | 40 | `Project76Profile.exe+80379B8` | Oui |
| `fTimeToMaxCursorAcceleration:Client` | Client : temps + vers + maximum + curseur + accélération | 1.5 | `Project76Profile.exe+8047800` |  |
| `fValidationCastRadius:NetworkMotion` | Mouvement en réseau : validation + lancer + rayon | 5 | `Project76Profile.exe+8037998` |  |
| `iAutoJoinBabylonFill:Login` | Connexion : automatique + rejoindre + Babylon (mode de jeu) + « fill » | 0 | `Project76Profile.exe+8041FE8` |  |
| `iAutoJoinBabylonMode:Login` | Connexion : automatique + rejoindre + Babylon (mode de jeu) + mode | 0 | `Project76Profile.exe+8041FC8` |  |
| `iBIEventBulkSendRateMS:BIEvents` | Statistiques envoyées : « bi » + événement + « bulk » + « send » + taux/rythme + millisecondes | 30000 | `Project76Profile.exe+7FCE0C0` |  |
| `iChallengeMenuSessionFrequencyMS:BIEvents` | Statistiques envoyées : défi + menu + session + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE640` |  |
| `iChallengePassBoardInteractionFrequencyMS:BIEvents` | Statistiques envoyées : défi + passe + « board » + interaction + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE740` |  |
| `iChallengePassBoardSessionFrequencyMS:BIEvents` | Statistiques envoyées : défi + passe + « board » + session + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE700` |  |
| `iClientCellStateChangeFrequencyMS:BIEvents` | Statistiques envoyées : client + cellule du monde + état + changement + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE2C0` |  |
| `iClientConsoleCommandFrequencyMS:BIEvents` | Statistiques envoyées : client + console + commande + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE840` |  |
| `iClientGraphicsSettingsFrequencyMS:BIEvents` | Statistiques envoyées : client + « graphics » + réglages + fréquence + millisecondes | 60000 | `Project76Profile.exe+7FCE1C0` |  |
| `iClientHardwareSpecificationFrequencyMS:BIEvents` | Statistiques envoyées : client + « hardware » + « specification » + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE180` |  |
| `iClientHitchingFrequencyMS:BIEvents` | Statistiques envoyées : client + « hitching » + fréquence + millisecondes | 60000 | `Project76Profile.exe+7FCE140` |  |
| `iClientPerformanceFrequencyMS:BIEvents` | Statistiques envoyées : client + « performance » + fréquence + millisecondes | 60000 | `Project76Profile.exe+7FCE100` |  |
| `iClientRegionStatsFrequencyMS:BIEvents` | Statistiques envoyées : client + région + statistiques + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE280` |  |
| `iClientShutdownFrequencyMS:BIEvents` | Statistiques envoyées : client + arrêt + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE240` |  |
| `iClientSNRNotificationFrequencyMS:BIEvents` | Statistiques envoyées : client + « snr » + notification + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE780` |  |
| `iClientStartupFrequencyMS:BIEvents` | Statistiques envoyées : client + « startup » + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE200` |  |
| `iCraftingRequestTimeOutInSeconds:Client` | Client : fabrication + demande + temps + sortie + dans + secondes | 6 | `Project76Profile.exe+805DE48` | Peut-être |
| `iDefaultClientPort:Network` | Réseau : par défaut + client + « port » | -1 | `Project76Profile.exe+804DCD8` |  |
| `iDefaultConnectPort:Network` | Réseau : par défaut + connexion + « port » | 3000 | `Project76Profile.exe+804DD18` |  |
| `iDefaultRequestTimeoutInMs:DownloadManager` | DownloadManager : par défaut + demande + délai dépassé + dans + millisecondes | 0 | `Project76Profile.exe+8056A80` |  |
| `iDefaultServerPort:Network` | Réseau : par défaut + serveur + « port » | 3000 | `Project76Profile.exe+804DC38` | Lié au serveur |
| [[iEnableEventLogging\|iEnableEventLogging:Bethesda.net]] | Compte Bethesda.net : activer + événement + journal | -1 | `Project76Profile.exe+80F3E18` |  |
| `iEnableMFA:Bethesda.net` | Compte Bethesda.net : activer + « mfa » | 1 | `Project76Profile.exe+80F3E38` | Peut-être |
| [[iEntitlementsPlatformId\|iEntitlementsPlatformId:Bethesda.net]] | Compte Bethesda.net : « entitlements » + plateforme + « id » | 0 | `Project76Profile.exe+80F3DD8` |  |
| [[iEntitlementsProductId\|iEntitlementsProductId:Bethesda.net]] | Compte Bethesda.net : « entitlements » + « product » + « id » | 0 | `Project76Profile.exe+80F3DB8` |  |
| `iFO1MembershipUpsellFrequencyMS:BIEvents` | Statistiques envoyées : « fo » + 1 + « membership » + « upsell » + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE600` |  |
| `iMMFullyConnectedFrequencyMS:BIEvents` | Statistiques envoyées : « mm » + « fully » + « connected » + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE5C0` |  |
| `iMMInitializedConnectionFrequencyMS:BIEvents` | Statistiques envoyées : « mm » + « initialized » + connexion + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE580` |  |
| `iMMRequestCompleteFrequencyMS:BIEvents` | Statistiques envoyées : « mm » + demande + terminé + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE540` |  |
| `iMMRequestOpenFrequencyMS:BIEvents` | Statistiques envoyées : « mm » + demande + ouvrir + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE500` |  |
| `iMotdProductId:Bethesda.net` | Compte Bethesda.net : « motd » + « product » + « id » | 0 | `Project76Profile.exe+80F3DF8` | Peut-être |
| `iMTXItemFavoritedFrequencyMS:BIEvents` | Statistiques envoyées : « mtx » + objet + « favorited » + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE480` |  |
| `iMTXItemInspectedFrequencyMS:BIEvents` | Statistiques envoyées : « mtx » + objet + « inspected » + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE440` |  |
| `iMTXStorePurchaseFrequencyMS:BIEvents` | Statistiques envoyées : « mtx » + boutique + achat + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE3C0` |  |
| `iMTXStoreSessionFrequencyMS:BIEvents` | Statistiques envoyées : « mtx » + boutique + session + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE400` |  |
| `iPendingInteractionRequestTimeOutInSeconds:Client` | Client : en attente + interaction + demande + temps + sortie + dans + secondes | 30 | `Project76Profile.exe+805DE68` |  |
| `iPendingInteractionShowWaitingMessage:Client` | Client : en attente + interaction + afficher + attente + message | 10 | `Project76Profile.exe+805DE88` |  |
| `iPhotomodePhotoTakenFrequencyMS:BIEvents` | Statistiques envoyées : mode photo + photo + reçu + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE340` |  |
| `iPhotomodeSessionFrequencyMS:BIEvents` | Statistiques envoyées : mode photo + session + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE300` |  |
| `iRequestTimeOutOnPushyDropMS:Platform` | Plateforme : demande + temps + sortie + actif/sur + « pushy » + lâcher + millisecondes | 30000 | `Project76Profile.exe+80574E0` |  |
| `iSplashSessionFrequencyMS:BIEvents` | Statistiques envoyées : éclaboussure + session + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE4C0` |  |
| `iTACGraphicsFrequencyMS:BIEvents` | Statistiques envoyées : « tac » + « graphics » + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE7C0` |  |
| `iTACStandardFrequencyMS:BIEvents` | Statistiques envoyées : « tac » + standard + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE800` |  |
| `iWorkshopPurchaseFrequencyMS:BIEvents` | Statistiques envoyées : atelier + achat + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE380` |  |
| `iWorldTeamInvitationSentFrequencyMS:BIEvents` | Statistiques envoyées : monde + équipe + « invitation » + envoyé + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE680` |  |
