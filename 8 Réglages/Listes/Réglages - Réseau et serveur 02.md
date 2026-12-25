---
type: "liste"
---
# Réglages - Réseau et serveur 02

Retour : [[Réglages - Réseau et serveur]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `iWorldTeamJoinFrequencyMS:BIEvents` | Statistiques envoyées : monde + équipe + rejoindre + fréquence + millisecondes | 0 | `Project76Profile.exe+7FCE6C0` |  |
| [[uAcceptJoinAsTeamTimeoutMS]] | accepter + rejoindre + comme + équipe + délai dépassé + millisecondes | 45000 | `Project76Profile.exe+8028640` |  |
| [[uActorDefaultMotionSimulationDelay\|uActorDefaultMotionSimulationDelay:NetworkMotion]] | Mouvement en réseau : personnage + par défaut + mouvement + « simulation » + délai | 100 | `Project76Profile.exe+816A0F8` |  |
| `uActorDirectionSmoothTimeMillisec:NetworkMotion` | Mouvement en réseau : personnage + direction + « smooth » + temps + « millisec » | 100 | `Project76Profile.exe+805C740` |  |
| `uBezierControlTimeIntervalMs:NetworkMotion` | Mouvement en réseau : « bezier » + contrôle + temps + intervalle + millisecondes | 40 | `Project76Profile.exe+816B970` |  |
| [[uBezierInterpolationControlCount\|uBezierInterpolationControlCount:NetworkMotion]] | Mouvement en réseau : « bezier » + interpolation + contrôle + nombre | 5 | `Project76Profile.exe+816B930` |  |
| `uBezierInterpolationPendingCountRequire:NetworkMotion` | Mouvement en réseau : « bezier » + interpolation + en attente + nombre + « require » | 2 | `Project76Profile.exe+816B950` |  |
| `uClientLantencyMax:Platform` | Plateforme : client + « lantency » + maximum | 2000 | `Project76Profile.exe+80F4350` |  |
| `uClientLatencyMin:Platform` | Plateforme : client + « latency » + minimum | 500 | `Project76Profile.exe+80F4330` |  |
| `uClientRealtimeMetricsLoadingScreenIgnoreMS:Client` | Client : client + « realtime » + « metrics » + chargement + écran + ignorer + millisecondes | 250 | `Project76Profile.exe+804F8A0` |  |
| [[uClientRealtimeMetricsSpikeFrameThreshold\|uClientRealtimeMetricsSpikeFrameThreshold:Client]] | Client : client + « realtime » + « metrics » + « spike » + image + seuil | 10 | `Project76Profile.exe+804F8C0` |  |
| [[uContinuousValidSearchThreshold\|uContinuousValidSearchThreshold:NetworkMotion]] | Mouvement en réseau : continu + valable + recherche + seuil | 5 | `Project76Profile.exe+8037978` |  |
| `uCPUUtilizationFrequencyMS:BIEvents` | Statistiques envoyées : « cpu » + « utilization » + fréquence + millisecondes | 30 | `Project76Profile.exe+7FCE080` | Peut-être |
| `uDefaultBIRetries:Platform` | Plateforme : par défaut + « bi » + « retries » | 0 | `Project76Profile.exe+80F4410` |  |
| `uDefaultRetries:Platform` | Plateforme : par défaut + « retries » | 3 | `Project76Profile.exe+80F43F0` |  |
| `uDeferredComponentUpdateBufferSize:Network` | Réseau : « deferred » + composant + mise à jour + mémoire tampon + taille | 65536 | `Project76Profile.exe+804FA50` |  |
| [[uDelayInMSBetweenDownloadRequests\|uDelayInMSBetweenDownloadRequests:DownloadManager]] | DownloadManager : délai + dans + millisecondes + entre + téléchargement + demandes | 100 | `Project76Profile.exe+8056A00` |  |
| [[uDtAdjustDurationMs\|uDtAdjustDurationMs:NetworkMotion]] | Mouvement en réseau : « dt » + ajustement + durée + millisecondes | 800 | `Project76Profile.exe+816A198` |  |
| `uExemptSpeedValidationTimeMS:NetworkMotion` | Mouvement en réseau : « exempt » + vitesse + validation + temps + millisecondes | 2000 | `Project76Profile.exe+8037A58` | Oui |
| [[uFriendManagerNumRetries\|uFriendManagerNumRetries:Platform]] | Plateforme : ami + gestionnaire + nombre + « retries » | 5 | `Project76Profile.exe+806BC10` |  |
| [[uHigherBoundInterpolationDelay\|uHigherBoundInterpolationDelay:NetworkMotion]] | Mouvement en réseau : « higher » + « bound » + interpolation + délai | 400 | `Project76Profile.exe+816A138` |  |
| [[uHttpDefaultConnectionTimeout\|uHttpDefaultConnectionTimeout:Platform]] | Plateforme : « http » + par défaut + connexion + délai dépassé | 10000 | `Project76Profile.exe+80F42E0` |  |
| [[uHttpDefaultTimeout\|uHttpDefaultTimeout:Platform]] | Plateforme : « http » + par défaut + délai dépassé | 30000 | `Project76Profile.exe+80F42C0` |  |
| `uiDefaultNumSearchResults:Bethesda.net` | Compte Bethesda.net : I + par défaut + nombre + recherche + résultats | 98 | `Project76Profile.exe+80473F8` |  |
| `uiMaxNumberOfBulkBIEventsSentPerFrame:BIEvents` | Statistiques envoyées : I + maximum + nombre + de + « bulk » + « bi » + événement + envoyé + par + image | 2 | `Project76Profile.exe+7FCE060` |  |
| [[uJoinAsTeamTimeoutReceiverOffsetMS]] | rejoindre + comme + équipe + délai dépassé + « receiver » + décalage + millisecondes | 15000 | `Project76Profile.exe+8028660` |  |
| `uLargeDataStreamTrackSizeLimit:Server` | Serveur : grand + données + flux + suivi + taille + limite | 30 | `Project76Profile.exe+8056FB0` | Oui |
| `uLargeDataStreamTrackTimeLimitMS:Server` | Serveur : grand + données + flux + suivi + temps + limite + millisecondes | 5000 | `Project76Profile.exe+8056FD0` | Oui |
| `uLocalSnapshotInsertInterval:NetworkMotion` | Mouvement en réseau : local + état envoyé au réseau + « insert » + intervalle | 100 | `Project76Profile.exe+804F600` | Peut-être |
| [[uLowerBoundInterpolationDelay\|uLowerBoundInterpolationDelay:NetworkMotion]] | Mouvement en réseau : « lower » + « bound » + interpolation + délai | 80 | `Project76Profile.exe+816A118` |  |
| [[uMaxConcurrentDownloadStreams\|uMaxConcurrentDownloadStreams:DownloadManager]] | DownloadManager : maximum + « concurrent » + téléchargement + flux | 10 | `Project76Profile.exe+8056A20` |  |
| `uMaxRequestRetries:DownloadManager` | DownloadManager : maximum + demande + « retries » | 3 | `Project76Profile.exe+8056A60` |  |
| `uMotionValidationDetailLogInterval:NetworkMotion` | Mouvement en réseau : mouvement + validation + « detail » + journal + intervalle | 1000 | `Project76Profile.exe+8037A78` | Oui |
| [[uNetworkTickFPS\|uNetworkTickFPS:Network]] | Réseau : réseau + « tick » + images par seconde | 60 | `Project76Profile.exe+804DBB8` |  |
| `uNumFramesBeforeImageRelease:Bethesda.net` | Compte Bethesda.net : nombre + image + avant + relâcher | 2 | `Project76Profile.exe+80473D8` |  |
| [[uNumIntervalsUntilSnapshotStagnationDetermined\|uNumIntervalsUntilSnapshotStagnationDetermined:Network]] | Réseau : nombre + intervalle + jusqu'à + état envoyé au réseau + « stagnation » + « determined » | 20 | `Project76Profile.exe+803E380` |  |
| `uNumThreads:WebServer` | WebServer : nombre + fil d'exécution | 10 | `Project76Profile.exe+81AA8A0` |  |
| [[uOverrideCatalogId\|uOverrideCatalogId:Platform]] | Plateforme : remplacer + « catalog » + « id » | 4294967295 | `Project76Profile.exe+803E938` |  |
| `uOverrideCatalogTime:Platform` | Plateforme : remplacer + « catalog » + temps | 0 | `Project76Profile.exe+803E918` |  |
| `uPersistentUuidData0:Bethesda.net` | Compte Bethesda.net : « persistent » + « uuid » + données + 0 | 1162583892 | `Project76Profile.exe+80F3E98` | Peut-être |
| `uPersistentUuidData1:Bethesda.net` | Compte Bethesda.net : « persistent » + « uuid » + données + 1 | 3087485216 | `Project76Profile.exe+80F3EB8` | Peut-être |
| `uPersistentUuidData2:Bethesda.net` | Compte Bethesda.net : « persistent » + « uuid » + données + 2 | 2713158432 | `Project76Profile.exe+80F3ED8` | Peut-être |
| `uPersistentUuidData3:Bethesda.net` | Compte Bethesda.net : « persistent » + « uuid » + données + 3 | 1065892246 | `Project76Profile.exe+80F3EF8` | Peut-être |
| `uPingAttempts:Platform` | Plateforme : signal/latence + « attempts » | 5 | `Project76Profile.exe+80F49C8` |  |
| `uPingTimeoutMilliSec:Platform` | Plateforme : signal/latence + délai dépassé + « milli » + secondes | 3000 | `Project76Profile.exe+80F49E8` |  |
| [[uRangeGetChunkSizeInBytes\|uRangeGetChunkSizeInBytes:DownloadManager]] | DownloadManager : portée + obtenir + « chunk » + taille + dans + « bytes » | 5242880 | `Project76Profile.exe+8056A40` |  |
| `uRegionMaxPingMs:Platform` | Plateforme : région + maximum + signal/latence + millisecondes | 10000 | `Project76Profile.exe+80F4998` |  |
| `uRequestTimeoutMs:WebServer` | WebServer : demande + délai dépassé + millisecondes | 30000 | `Project76Profile.exe+81AA880` |  |
| `uRequestTimeoutWarningMs` | demande + délai dépassé + avertissement + millisecondes | 20000 | `Project76Profile.exe+81AA8C0` |  |
| `uServerWarmUpTimeSec:Server` | Serveur : serveur + « warm » + haut + temps + secondes | 0 | `Project76Profile.exe+8059D20` | Oui |
| [[uShutdownCallbackTimeout\|uShutdownCallbackTimeout:BIEvents]] | Statistiques envoyées : arrêt + « callback » + délai dépassé | 5000 | `Project76Profile.exe+7FCE0A0` |  |
| [[uSimulationTimeResetThreshold\|uSimulationTimeResetThreshold:NetworkMotion]] | Mouvement en réseau : « simulation » + temps + remise à zéro + seuil | 800 | `Project76Profile.exe+816A1B8` |  |
| `uSnapshotLogging:Network` | Réseau : état envoyé au réseau + journal | 0 | `Project76Profile.exe+804DCB8` |  |
| [[uStashActivatorBlueprintDuplicateHashing\|uStashActivatorBlueprintDuplicateHashing:Server]] | Serveur : réserve + « activator » + plan + copie + « hashing » | 1 | `Project76Profile.exe+7FD3038` | Oui |
| `uTitleStorageBufferSize:Bethesda.net` | Compte Bethesda.net : titre + « storage » + mémoire tampon + taille | 1048576 | `Project76Profile.exe+80F3CC0` |  |
| [[uTolerateSupportCheckFrameCount\|uTolerateSupportCheckFrameCount:NetworkMotion]] | Mouvement en réseau : « tolerate » + « support » + vérification + image + nombre | 20 | `Project76Profile.exe+8037958` | Oui |
