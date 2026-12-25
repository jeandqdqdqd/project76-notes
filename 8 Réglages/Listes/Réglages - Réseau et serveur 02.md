---
type: "liste"
---
# Réglages - Réseau et serveur 02

Retour : [[Réglages - Réseau et serveur]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `iWorldTeamJoinFrequencyMS:BIEvents` | Statistiques envoyées, monde, équipe : rythme d'entrée, en millisecondes | 0 | `Project76Profile.exe+7FCE6C0` |  |
| [[uAcceptJoinAsTeamTimeoutMS]] | Acceptation, entrée, en tant que : délai avant abandon de l'équipe, en millisecondes | 45000 | `Project76Profile.exe+8028640` |  |
| [[uActorDefaultMotionSimulationDelay\|uActorDefaultMotionSimulationDelay:NetworkMotion]] | Mouvement en réseau, personnages, déplacement : délai par défaut de la simulation | 100 | `Project76Profile.exe+816A0F8` |  |
| `uActorDirectionSmoothTimeMillisec:NetworkMotion` | Mouvement en réseau, personnages, direction : durée d'adoucissement, en millisecondes | 100 | `Project76Profile.exe+805C740` |  |
| `uBezierControlTimeIntervalMs:NetworkMotion` | Mouvement en réseau, courbe, commandes : rythme de durée, en millisecondes | 40 | `Project76Profile.exe+816B970` |  |
| [[uBezierInterpolationControlCount\|uBezierInterpolationControlCount:NetworkMotion]] | Mouvement en réseau, courbe, transition douce : nombre des commandes | 5 | `Project76Profile.exe+816B930` |  |
| `uBezierInterpolationPendingCountRequire:NetworkMotion` | Mouvement en réseau, courbe, « Require » : nombre en attente de transition douce | 2 | `Project76Profile.exe+816B950` |  |
| `uClientLantencyMax:Platform` | Plateforme, ton jeu (client) : « Lantency » maximum | 2000 | `Project76Profile.exe+80F4350` |  |
| `uClientLatencyMin:Platform` | Plateforme, ton jeu (client) : délai minimum | 500 | `Project76Profile.exe+80F4330` |  |
| `uClientRealtimeMetricsLoadingScreenIgnoreMS:Client` | Ton jeu (client), en temps réel, mesures techniques, sans tenir compte : l'écran de chargement, en millisecondes | 250 | `Project76Profile.exe+804F8A0` |  |
| [[uClientRealtimeMetricsSpikeFrameThreshold\|uClientRealtimeMetricsSpikeFrameThreshold:Client]] | Ton jeu (client), en temps réel, mesures techniques, pics : seuil des images | 10 | `Project76Profile.exe+804F8C0` |  |
| [[uContinuousValidSearchThreshold\|uContinuousValidSearchThreshold:NetworkMotion]] | Mouvement en réseau : seuil de recherche continue permise | 5 | `Project76Profile.exe+8037978` |  |
| `uCPUUtilizationFrequencyMS:BIEvents` | Statistiques envoyées, processeur : rythme de « Utilization », en millisecondes | 30 | `Project76Profile.exe+7FCE080` | Peut-être |
| `uDefaultBIRetries:Platform` | Plateforme, mesures techniques : essais par défaut | 0 | `Project76Profile.exe+80F4410` |  |
| `uDefaultRetries:Platform` | Plateforme : essais par défaut | 3 | `Project76Profile.exe+80F43F0` |  |
| `uDeferredComponentUpdateBufferSize:Network` | Réseau, « Deferred », composants, mise à jour : taille de réserve | 65536 | `Project76Profile.exe+804FA50` |  |
| [[uDelayInMSBetweenDownloadRequests\|uDelayInMSBetweenDownloadRequests:DownloadManager]] | DownloadManager, demande : délai entre le téléchargement, en millisecondes | 100 | `Project76Profile.exe+8056A00` |  |
| [[uDtAdjustDurationMs\|uDtAdjustDurationMs:NetworkMotion]] | Mouvement en réseau, « Dt » : durée de correction, en millisecondes | 800 | `Project76Profile.exe+816A198` |  |
| `uExemptSpeedValidationTimeMS:NetworkMotion` | Mouvement en réseau, exception, vitesse : durée de vérification, en millisecondes | 2000 | `Project76Profile.exe+8037A58` | Oui |
| [[uFriendManagerNumRetries\|uFriendManagerNumRetries:Platform]] | Plateforme, alliés, essais : nombre de la gestion | 5 | `Project76Profile.exe+806BC10` |  |
| [[uHigherBoundInterpolationDelay\|uHigherBoundInterpolationDelay:NetworkMotion]] | Mouvement en réseau, limite haute : délai de transition douce | 400 | `Project76Profile.exe+816A138` |  |
| [[uHttpDefaultConnectionTimeout\|uHttpDefaultConnectionTimeout:Platform]] | Plateforme, adresse réseau : délai avant abandon par défaut de la connexion | 10000 | `Project76Profile.exe+80F42E0` |  |
| [[uHttpDefaultTimeout\|uHttpDefaultTimeout:Platform]] | Plateforme : délai avant abandon par défaut de l'adresse réseau | 30000 | `Project76Profile.exe+80F42C0` |  |
| `uiDefaultNumSearchResults:Bethesda.net` | Compte Bethesda.net, recherche, résultat : nombre par défaut | 98 | `Project76Profile.exe+80473F8` |  |
| `uiMaxNumberOfBulkBIEventsSentPerFrame:BIEvents` | Statistiques envoyées, en gros, mesures techniques, événements, envoi, par image : nombre maximum | 2 | `Project76Profile.exe+7FCE060` |  |
| [[uJoinAsTeamTimeoutReceiverOffsetMS]] | Entrée, en tant que, équipe, délai avant abandon : décalage de « Receiver », en millisecondes | 15000 | `Project76Profile.exe+8028660` |  |
| `uLargeDataStreamTrackSizeLimit:Server` | Serveur, données grands, chargement progressif : taille limite de suivi | 30 | `Project76Profile.exe+8056FB0` | Oui |
| `uLargeDataStreamTrackTimeLimitMS:Server` | Serveur, données grands, chargement progressif, suivi : limite de durée, en millisecondes | 5000 | `Project76Profile.exe+8056FD0` | Oui |
| `uLocalSnapshotInsertInterval:NetworkMotion` | Mouvement en réseau, états envoyés par le réseau locals : rythme d'ajout | 100 | `Project76Profile.exe+804F600` | Peut-être |
| [[uLowerBoundInterpolationDelay\|uLowerBoundInterpolationDelay:NetworkMotion]] | Mouvement en réseau, limite basse : délai de transition douce | 80 | `Project76Profile.exe+816A118` |  |
| [[uMaxConcurrentDownloadStreams\|uMaxConcurrentDownloadStreams:DownloadManager]] | DownloadManager, « Concurrent », téléchargement : chargement progressif maximum | 10 | `Project76Profile.exe+8056A20` |  |
| `uMaxRequestRetries:DownloadManager` | DownloadManager, demande : essais maximum | 3 | `Project76Profile.exe+8056A60` |  |
| `uMotionValidationDetailLogInterval:NetworkMotion` | Mouvement en réseau, déplacement, vérification, détails : rythme du journal technique | 1000 | `Project76Profile.exe+8037A78` | Oui |
| [[uNetworkTickFPS\|uNetworkTickFPS:Network]] | Réseau, « Tick » : les images par seconde | 60 | `Project76Profile.exe+804DBB8` |  |
| `uNumFramesBeforeImageRelease:Bethesda.net` | Compte Bethesda.net, images avant l'image, relâchement : nombre | 2 | `Project76Profile.exe+80473D8` |  |
| [[uNumIntervalsUntilSnapshotStagnationDetermined\|uNumIntervalsUntilSnapshotStagnationDetermined:Network]] | Réseau, « Stagnation », « Determined » : rythme de nombre avant les états envoyés par le réseau | 20 | `Project76Profile.exe+803E380` |  |
| `uNumThreads:WebServer` | WebServer, calculs en parallèle : nombre | 10 | `Project76Profile.exe+81AA8A0` |  |
| [[uOverrideCatalogId\|uOverrideCatalogId:Platform]] | Plateforme, remplacement : identifiant de « Catalog » | 4294967295 | `Project76Profile.exe+803E938` |  |
| `uOverrideCatalogTime:Platform` | Plateforme, remplacement : durée de « Catalog » | 0 | `Project76Profile.exe+803E918` |  |
| `uPersistentUuidData0:Bethesda.net` | Compte Bethesda.net, données : identifiant continu (n° 0) | 1162583892 | `Project76Profile.exe+80F3E98` | Peut-être |
| `uPersistentUuidData1:Bethesda.net` | Compte Bethesda.net, données : identifiant continu (n° 1) | 3087485216 | `Project76Profile.exe+80F3EB8` | Peut-être |
| `uPersistentUuidData2:Bethesda.net` | Compte Bethesda.net, données : identifiant continu (n° 2) | 2713158432 | `Project76Profile.exe+80F3ED8` | Peut-être |
| `uPersistentUuidData3:Bethesda.net` | Compte Bethesda.net, données : identifiant continu (n° 3) | 1065892246 | `Project76Profile.exe+80F3EF8` | Peut-être |
| `uPingAttempts:Platform` | Plateforme, temps de réponse : essais | 5 | `Project76Profile.exe+80F49C8` |  |
| `uPingTimeoutMilliSec:Platform` | Plateforme : délai avant abandon du temps de réponse, en millisecondes | 3000 | `Project76Profile.exe+80F49E8` |  |
| [[uRangeGetChunkSizeInBytes\|uRangeGetChunkSizeInBytes:DownloadManager]] | DownloadManager, portée, obtention : taille des branches dans octets | 5242880 | `Project76Profile.exe+8056A40` |  |
| `uRegionMaxPingMs:Platform` | Plateforme, zone : le temps de réponse maximum, en millisecondes | 10000 | `Project76Profile.exe+80F4998` |  |
| `uRequestTimeoutMs:WebServer` | WebServer : délai avant abandon de demande, en millisecondes | 30000 | `Project76Profile.exe+81AA880` |  |
| `uRequestTimeoutWarningMs` | Alerte : délai avant abandon de demande, en millisecondes | 20000 | `Project76Profile.exe+81AA8C0` |  |
| `uServerWarmUpTimeSec:Server` | Serveur, « Warm » : durée vers le haut, en secondes | 0 | `Project76Profile.exe+8059D20` | Oui |
| [[uShutdownCallbackTimeout\|uShutdownCallbackTimeout:BIEvents]] | Statistiques envoyées, fermeture : délai avant abandon des appels | 5000 | `Project76Profile.exe+7FCE0A0` |  |
| [[uSimulationTimeResetThreshold\|uSimulationTimeResetThreshold:NetworkMotion]] | Mouvement en réseau, simulation, durée : seuil de remise à zéro | 800 | `Project76Profile.exe+816A1B8` |  |
| `uSnapshotLogging:Network` | Réseau, états envoyés par le réseau : le journal technique | 0 | `Project76Profile.exe+804DCB8` |  |
| [[uStashActivatorBlueprintDuplicateHashing\|uStashActivatorBlueprintDuplicateHashing:Server]] | Serveur, contenants, interaction, plans, doubles : « Hashing » | 1 | `Project76Profile.exe+7FD3038` | Oui |
| `uTitleStorageBufferSize:Bethesda.net` | Compte Bethesda.net, texte, stockage : taille de réserve | 1048576 | `Project76Profile.exe+80F3CC0` |  |
| [[uTolerateSupportCheckFrameCount\|uTolerateSupportCheckFrameCount:NetworkMotion]] | Mouvement en réseau, « Tolerate », prise en charge, vérification : nombre des images | 20 | `Project76Profile.exe+8037958` | Oui |
