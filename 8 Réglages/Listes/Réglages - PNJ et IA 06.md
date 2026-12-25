---
type: "liste"
---
# Réglages - PNJ et IA 06

Retour : [[Réglages - PNJ et IA]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `fCombatTargetEngagedLastSeenTimeMin` | Combat des PNJ, cible : durée la dernière fois déjà vue minimum de l'engagement | 3 | `Project76Profile.exe+80006C0` |  |
| [[fCombatTargetLocationAvoidNodeRadiusOffset]] | Combat des PNJ, cible, lieu, esquive, points : décalage de rayon | -16 | `Project76Profile.exe+8004C60` |  |
| `fCombatTargetLocationCurrentReservationDistanceMult` | Combat des PNJ, cible, lieu, réservation : multiplicateur de distance en cours | 0.75 | `Project76Profile.exe+8004C40` |  |
| `fCombatTargetLocationGoalDistanceOffsetAngle` | Combat des PNJ, cible, lieu, destination, distance : angle de décalage | 120 | `Project76Profile.exe+8004C80` |  |
| [[fCombatTargetLocationMaxDistance]] | Combat des PNJ, cible : distance maximum du lieu | 2048 | `Project76Profile.exe+8004C20` |  |
| `fCombatTargetLocationMinDistanceMult` | Combat des PNJ, cible, lieu : multiplicateur de distance minimum | 0.67 | `Project76Profile.exe+8004BE0` |  |
| `fCombatTargetLocationRadiusSizeMult` | Combat des PNJ, cible, lieu, rayon : multiplicateur de taille | 1.25 | `Project76Profile.exe+8004B40` |  |
| `fCombatTargetLocationRepositionAngleMult` | Combat des PNJ, cible, lieu, position : multiplicateur d'angle | 0.67 | `Project76Profile.exe+8004C00` |  |
| `fCombatTargetLocationWidthMax` | Combat des PNJ, cible : largeur maximum du lieu | 180 | `Project76Profile.exe+8004BA0` |  |
| `fCombatTargetLocationWidthMin` | Combat des PNJ, cible : largeur minimum du lieu | 10 | `Project76Profile.exe+8004B80` |  |
| `fCombatTargetLocationWidthSizeMult` | Combat des PNJ, cible, lieu, largeur : multiplicateur de taille | 2 | `Project76Profile.exe+8004B60` |  |
| [[fCombatTargetProxyMinHeight]] | Combat des PNJ, cible : hauteur minimum de remplaçant | 32 | `Project76Profile.exe+800C040` |  |
| [[fCombatTargetProxyMinRadius]] | Combat des PNJ, cible : rayon minimum de remplaçant | 16 | `Project76Profile.exe+800C020` |  |
| [[fCombatTargetRecentlySeenTime]] | Combat des PNJ : durée la dernière fois déjà vue de la cible | 15 | `Project76Profile.exe+8000720` |  |
| `fCombatTargetRefValidMinDistance` | Combat des PNJ, cible : distance permise minimum des objets placés | 256 | `Project76Profile.exe+8000A40` |  |
| `fCombatTargetSelectorAttackableObjectUnreachableTimeLimit` | Combat des PNJ, choix de la cible, attaque, objets, hors d'atteinte : limite de durée | 30 | `Project76Profile.exe+800C000` | Peut-être |
| `fCombatTargetSelectorAttackableObjectUpdateTime` | Combat des PNJ, choix de la cible, attaque, objets : durée de mise à jour | 1 | `Project76Profile.exe+800BFE0` |  |
| [[fCombatTargetSelectorDetectionTimeLimit]] | Combat des PNJ, choix de la cible, détection : limite de durée | 2 | `Project76Profile.exe+800B720` |  |
| `fCombatTargetSelectorDistanceHeightMult` | Combat des PNJ, choix de la cible, distance : multiplicateur de hauteur | 2 | `Project76Profile.exe+800B860` |  |
| `fCombatTargetSelectorDistanceMax` | Combat des PNJ, choix de la cible : distance maximum | 4096 | `Project76Profile.exe+800B840` |  |
| `fCombatTargetSelectorFocusTargetDistance` | Combat des PNJ, choix de la cible, mise au point : distance de la cible | 512 | `Project76Profile.exe+800BC60` |  |
| [[fCombatTargetSelectorFocusTargetLastAttackTime]] | Combat des PNJ, choix de la cible, mise au point : durée d'attaque la dernière fois | 5 | `Project76Profile.exe+800BC40` |  |
| [[fCombatTargetSelectorLastAttackTimeLimit]] | Combat des PNJ, choix de la cible, attaque la dernière fois : limite de durée | 5 | `Project76Profile.exe+800B780` |  |
| [[fCombatTargetSelectorLastKnownTimeLimit]] | Combat des PNJ, choix de la cible : limite de durée la dernière fois déjà vue | 1 | `Project76Profile.exe+800B7A0` |  |
| [[fCombatTargetSelectorLastKnownTimeMax]] | Combat des PNJ, choix de la cible : durée la dernière fois déjà vue maximum | 120 | `Project76Profile.exe+800B7C0` |  |
| [[fCombatTargetSelectorLastSuspectedTimeLimit]] | Combat des PNJ, choix de la cible, soupçon la dernière fois : limite de durée | 30 | `Project76Profile.exe+800B760` |  |
| [[fCombatTargetSelectorOptimalRangeMult]] | Combat des PNJ, choix de la cible : multiplicateur de portée idéale | 0.5 | `Project76Profile.exe+800B6E0` |  |
| [[fCombatTargetSelectorOptimalRangeOffset]] | Combat des PNJ, choix de la cible : décalage de portée idéale | 384 | `Project76Profile.exe+800B700` |  |
| `fCombatTargetSelectorPreferredLastDamageScoreMax` | Combat des PNJ, choix de la cible : note maximum de dégâts voulus la dernière fois | 12000 | `Project76Profile.exe+800BE40` |  |
| `fCombatTargetSelectorPreferredLastDamageScoreMin` | Combat des PNJ, choix de la cible : note minimum de dégâts voulus la dernière fois | 8000 | `Project76Profile.exe+800BE20` |  |
| `fCombatTargetSelectorPreferredLastDamageTimeMax` | Combat des PNJ, choix de la cible : durée maximum de dégâts voulus la dernière fois | 20 | `Project76Profile.exe+800BE80` |  |
| `fCombatTargetSelectorPreferredLastDamageTimeMin` | Combat des PNJ, choix de la cible : durée minimum de dégâts voulus la dernière fois | 5 | `Project76Profile.exe+800BE60` |  |
| [[fCombatTargetSelectorRecentLOSTimeLimit]] | Combat des PNJ, choix de la cible, ligne de vue la dernière fois : limite de durée | 2 | `Project76Profile.exe+800B740` |  |
| `fCombatTargetSelectorScore360LOS` | Combat des PNJ, choix de la cible, ligne de vue : note (n° 360) | 1000 | `Project76Profile.exe+800B7E0` |  |
| `fCombatTargetSelectorScoreAttackableObjectAngleMultMax` | Combat des PNJ, choix de la cible, note, attaque, objets : multiplicateur d'angle maximum | 0.1 | `Project76Profile.exe+800BFC0` | Peut-être |
| `fCombatTargetSelectorScoreAttackableObjectAngleMultMid` | Combat des PNJ, choix de la cible, note, attaque, objets : multiplicateur moyen d'angle | 0.25 | `Project76Profile.exe+800BFA0` | Peut-être |
| `fCombatTargetSelectorScoreAttackableObjectAngleMultMin` | Combat des PNJ, choix de la cible, note, attaque, objets : multiplicateur d'angle minimum | 1 | `Project76Profile.exe+800BF80` | Peut-être |
| `fCombatTargetSelectorScoreAttackableObjectMax` | Combat des PNJ, choix de la cible, attaque, objets : note maximum | 1 | `Project76Profile.exe+800BF60` |  |
| `fCombatTargetSelectorScoreCurrentTarget` | Combat des PNJ, choix de la cible : note en cours | 100 | `Project76Profile.exe+800B800` |  |
| `fCombatTargetSelectorScoreDistanceMax` | Combat des PNJ, choix de la cible : distance maximum de note | 1000 | `Project76Profile.exe+800B8A0` |  |
| `fCombatTargetSelectorScoreDistanceMin` | Combat des PNJ, choix de la cible : distance minimum de note | 1250 | `Project76Profile.exe+800B880` |  |
| [[fCombatTargetSelectorScoreFocusTarget]] | Combat des PNJ, choix de la cible, mise au point : note | -500 | `Project76Profile.exe+800BC80` |  |
| [[fCombatTargetSelectorScoreLastKnownTime]] | Combat des PNJ, choix de la cible : durée la dernière fois déjà vue de note | -1 | `Project76Profile.exe+800BD80` |  |
| `fCombatTargetSelectorScoreMax` | Combat des PNJ, choix de la cible : note maximum | 10000 | `Project76Profile.exe+800BDC0` |  |
| `fCombatTargetSelectorScorePreferredMax` | Combat des PNJ, choix de la cible : note maximum voulue | 20000 | `Project76Profile.exe+800BDE0` |  |
| `fCombatTargetSelectorScorePreferredTarget` | Combat des PNJ, choix de la cible, cible voulue : note | 10000 | `Project76Profile.exe+800BE00` |  |
| `fCombatTargetSelectorScoreSimpleBase` | Combat des PNJ, choix de la cible : note de base simple | 1000 | `Project76Profile.exe+800BDA0` |  |
| [[fCombatTargetSelectorScoreTargetBehind]] | Combat des PNJ, choix de la cible, vers l'arrière : note | 100 | `Project76Profile.exe+800B9E0` |  |
| `fCombatTargetSelectorScoreTargetClose` | Combat des PNJ, choix de la cible, de près : note | 50 | `Project76Profile.exe+800B8E0` |  |
| `fCombatTargetSelectorScoreTargetDirection` | Combat des PNJ, choix de la cible, note : direction de la cible | 100 | `Project76Profile.exe+800B940` |  |
| [[fCombatTargetSelectorScoreTargetDying]] | Combat des PNJ, choix de la cible, mort : note | -500 | `Project76Profile.exe+800BD00` |  |
| [[fCombatTargetSelectorScoreTargetEngaged]] | Combat des PNJ, choix de la cible, engagement : note | 100 | `Project76Profile.exe+800B900` |  |
| `fCombatTargetSelectorScoreTargetFleeing` | Combat des PNJ, choix de la cible, fuite : note | -500 | `Project76Profile.exe+800BD20` |  |
| `fCombatTargetSelectorScoreTargetMountedMelee` | Combat des PNJ, choix de la cible, monture, au corps à corps : note | -1000 | `Project76Profile.exe+800BD40` |  |
| `fCombatTargetSelectorScoreTargetSharedBonus` | Combat des PNJ, choix de la cible, note : bonus de partage | 50 | `Project76Profile.exe+800B980` |  |
| [[fCombatTargetSelectorScoreTargetSharedPenalty]] | Combat des PNJ, choix de la cible, note : pénalité de partage | -100 | `Project76Profile.exe+800B9A0` |  |
| [[fCombatTargetSelectorScoreTargetSpaceInvalid]] | Combat des PNJ, choix de la cible, note, refus : espace de la cible | -30000 | `Project76Profile.exe+800BCE0` |  |
| [[fCombatTargetSelectorScoreTargetUnreachable]] | Combat des PNJ, choix de la cible, hors d'atteinte : note | -20000 | `Project76Profile.exe+800BCA0` |  |
| `fCombatTargetSelectorScoreThreatPercent1` | Combat des PNJ, choix de la cible, menace : note (n° 1), en pourcentage | -500 | `Project76Profile.exe+800BB80` |  |
| `fCombatTargetSelectorScoreThreatPercent2` | Combat des PNJ, choix de la cible, menace : note (n° 2), en pourcentage | -250 | `Project76Profile.exe+800BBA0` |  |
| [[fCombatTargetSelectorScoreThreatPercent3]] | Combat des PNJ, choix de la cible, menace : note (n° 3), en pourcentage | 0 | `Project76Profile.exe+800BBC0` |  |
| [[fCombatTargetSelectorScoreThreatPercent4]] | Combat des PNJ, choix de la cible, menace : note (n° 4), en pourcentage | 150 | `Project76Profile.exe+800BBE0` |  |
| [[fCombatTargetSelectorScoreThreatPercent5]] | Combat des PNJ, choix de la cible, menace : note (n° 5), en pourcentage | 250 | `Project76Profile.exe+800BC00` |  |
| [[fCombatTargetSelectorScoreUndetected]] | Combat des PNJ, choix de la cible, sans être vu : note | -100000 | `Project76Profile.exe+800BD60` |  |
| `fCombatTargetSelectorScoreWorkshopObjectAngleMultMax` | Combat des PNJ, choix de la cible, note, atelier, objets : multiplicateur d'angle maximum | 0.1 | `Project76Profile.exe+800BF00` |  |
| `fCombatTargetSelectorScoreWorkshopObjectAngleMultMid` | Combat des PNJ, choix de la cible, note, atelier, objets : multiplicateur moyen d'angle | 0.25 | `Project76Profile.exe+800BEE0` |  |
| `fCombatTargetSelectorScoreWorkshopObjectAngleMultMin` | Combat des PNJ, choix de la cible, note, atelier, objets : multiplicateur d'angle minimum | 1 | `Project76Profile.exe+800BEC0` |  |
| `fCombatTargetSelectorScoreWorkshopObjectMax` | Combat des PNJ, choix de la cible, atelier, objets : note maximum | 1 | `Project76Profile.exe+800BEA0` |  |
| `fCombatTargetSelectorSwitchedUpdateTime` | Combat des PNJ, choix de la cible, changement : durée de mise à jour | 3 | `Project76Profile.exe+800B6C0` |  |
| [[fCombatTargetSelectorTargetBehindLastAttackTime]] | Combat des PNJ, choix de la cible, vers l'arrière : durée d'attaque la dernière fois | 5 | `Project76Profile.exe+800B9C0` |  |
| `fCombatTargetSelectorTargetCloseDistance` | Combat des PNJ, choix de la cible : distance de près | 256 | `Project76Profile.exe+800B8C0` |  |
| `fCombatTargetSelectorThreatDistanceMax` | Combat des PNJ, choix de la cible : distance maximum de la menace | 3072 | `Project76Profile.exe+800BA80` |  |
| `fCombatTargetSelectorThreatDistanceMin` | Combat des PNJ, choix de la cible : distance minimum de la menace | 1536 | `Project76Profile.exe+800BA60` |  |
| `fCombatTargetSelectorThreatDistanceMultMax` | Combat des PNJ, choix de la cible, menace : multiplicateur de distance maximum | 0.25 | `Project76Profile.exe+800BAC0` |  |
| `fCombatTargetSelectorThreatDistanceMultMin` | Combat des PNJ, choix de la cible, menace : multiplicateur de distance minimum | 1 | `Project76Profile.exe+800BAA0` |  |
| `fCombatTargetSelectorThreatEngagedDistanceOffset` | Combat des PNJ, choix de la cible, menace, engagement : décalage de distance | 768 | `Project76Profile.exe+800BA40` |  |
| `fCombatTargetSelectorThreatPercent1` | Combat des PNJ, choix de la cible : la menace (n° 1), en pourcentage | 0.01 | `Project76Profile.exe+800BAE0` |  |
| `fCombatTargetSelectorThreatPercent2` | Combat des PNJ, choix de la cible : la menace (n° 2), en pourcentage | 0.05 | `Project76Profile.exe+800BB00` |  |
| [[fCombatTargetSelectorThreatPercent3]] | Combat des PNJ, choix de la cible : la menace (n° 3), en pourcentage | 0.1 | `Project76Profile.exe+800BB20` |  |
| `fCombatTargetSelectorThreatPercent4` | Combat des PNJ, choix de la cible : la menace (n° 4), en pourcentage | 0.25 | `Project76Profile.exe+800BB40` |  |
| [[fCombatTargetSelectorThreatPercent5]] | Combat des PNJ, choix de la cible : la menace (n° 5), en pourcentage | 0.5 | `Project76Profile.exe+800BB60` |  |
| `fCombatTargetSelectorThreatPercentMemberHealthMultMax` | Combat des PNJ, choix de la cible, menace, membres du groupe : multiplicateur maximum de la vie, en pourcentage | 0.33 | `Project76Profile.exe+800BA20` |  |
| `fCombatTargetSelectorThreatPercentMemberHealthMultMin` | Combat des PNJ, choix de la cible, menace, membres du groupe : multiplicateur minimum de la vie, en pourcentage | 0.1 | `Project76Profile.exe+800BA00` |  |
| `fCombatTargetSelectorUpdateTime` | Combat des PNJ, choix de la cible : durée de mise à jour | 1 | `Project76Profile.exe+800B6A0` |  |
| [[fCombatTargetSelectorWorkshopObjectUnreachableTimeLimit]] | Combat des PNJ, choix de la cible, atelier, objets, hors d'atteinte : limite de durée | 30 | `Project76Profile.exe+800BF40` |  |
| `fCombatTargetSelectorWorkshopObjectUpdateTime` | Combat des PNJ, choix de la cible, atelier, objets : durée de mise à jour | 1 | `Project76Profile.exe+800BF20` |  |
| `fCombatTargetThreatenedDistanceThreshold` | Combat des PNJ, cible, menace : seuil de distance | 512 | `Project76Profile.exe+8000760` |  |
| [[fCombatTargetValidLastSeenTime]] | Combat des PNJ : durée permise la dernière fois déjà vue de la cible | 60 | `Project76Profile.exe+8000740` |  |
| `fCombatTargetVisibilityDecayRate` | Combat des PNJ, cible, visibilité : rythme d'atténuation | 0.1 | `Project76Profile.exe+80007A0` |  |
| [[fCombatTargetVisibilityGrowthRate]] | Combat des PNJ, cible, visibilité : rythme de hausse | 0.15 | `Project76Profile.exe+8000780` |  |
| `fCombatThreatAnticipateTime` | Combat des PNJ, danger : durée d'anticipation | 1 | `Project76Profile.exe+8009020` |  |
| `fCombatThreatBufferRadius` | Combat des PNJ, danger : rayon de réserve | 16 | `Project76Profile.exe+8009080` |  |
| `fCombatThreatCacheVelocityTime` | Combat des PNJ, danger, données gardées : durée de vitesse | 0.33 | `Project76Profile.exe+8008FA0` |  |
| [[fCombatThreatCheckLocationTime]] | Combat des PNJ, danger, vérification : durée du lieu | 3 | `Project76Profile.exe+80090C0` |  |
| [[fCombatThreatCollisionMaximumMoveTime]] | Combat des PNJ, danger, collisions : durée maximum de déplacement | 0.5 | `Project76Profile.exe+80090A0` |  |
| `fCombatThreatDangerousObjectHealth` | Combat des PNJ, danger, menace, objets : la vie | 30 | `Project76Profile.exe+80091A0` |  |
| [[fCombatThreatLOFExpireTime]] | Combat des PNJ, danger, ligne de vue : durée de délai avant abandon | 0.25 | `Project76Profile.exe+80092E0` |  |
| [[fCombatThreatLOFMaxLength]] | Combat des PNJ, danger : longueur maximum de ligne de vue | 4096 | `Project76Profile.exe+80092C0` |  |
| `fCombatThreatLOFSpeedThreshold` | Combat des PNJ, danger, ligne de vue : seuil de vitesse | 2500 | `Project76Profile.exe+80092A0` |  |
| `fCombatThreatMeleeExpireTime` | Combat des PNJ, danger, au corps à corps : durée de délai avant abandon | 0.5 | `Project76Profile.exe+8009300` |  |
| `fCombatThreatMissedThreatAnticipateTime` | Combat des PNJ, danger, menace manquante : durée d'anticipation | 0.25 | `Project76Profile.exe+8009040` |  |
| `fCombatThreatMissedThreatRadius` | Combat des PNJ, danger : rayon de la menace manquante | 64 | `Project76Profile.exe+8009060` |  |
| `fCombatThreatRatioUpdateTime` | Combat des PNJ, danger, coefficient : durée de mise à jour | 5 | `Project76Profile.exe+800FF10` |  |
| [[fCombatThreatSetupPathAnticipateTime]] | Combat des PNJ, danger, préparation, chemins : durée d'anticipation | 0.5 | `Project76Profile.exe+8009120` |  |
| `fCombatThreatSetupPathAvoidNodeCost` | Combat des PNJ, danger, préparation, chemins, esquive : prix des points | 1.5 | `Project76Profile.exe+8009140` |  |
| [[fCombatThreatSetupPathEndTime]] | Combat des PNJ, danger, préparation, chemins : l'heure de fin | 10 | `Project76Profile.exe+8009100` |  |
| [[fCombatThreatSetupPathStartTime]] | Combat des PNJ, danger, préparation, chemins : l'heure de début | 0.25 | `Project76Profile.exe+80090E0` |  |
| `fCombatThreatUpdateTimeMax` | Combat des PNJ, danger : durée maximum de mise à jour | 0.25 | `Project76Profile.exe+8009000` |  |
| [[fCombatThreatUpdateTimeMin]] | Combat des PNJ, danger : durée minimum de mise à jour | 0.125 | `Project76Profile.exe+8008FE0` |  |
| [[fCombatUnreachableTargetCheckTime]] | Combat des PNJ, hors d'atteinte, cible : durée de vérification | 1 | `Project76Profile.exe+800B640` |  |
| [[fCombatUnreachableTargetCurrentScoreMult]] | Combat des PNJ, hors d'atteinte, cible : multiplicateur de note en cours | 2 | `Project76Profile.exe+800B660` |  |
| [[fCombatUnreachableTargetPlayerScoreMult]] | Combat des PNJ, hors d'atteinte, cible, joueur : multiplicateur de note | 2 | `Project76Profile.exe+800B680` |  |
| [[fCombatUseTurretTargetAngleThreshold]] | Combat des PNJ, utilisation, tourelles, cible : seuil d'angle | 50 | `Project76Profile.exe+800B260` |  |
| `fCombatViewDistanceThreshold` | Combat des PNJ, regard : seuil de distance | 384 | `Project76Profile.exe+8007F20` |  |
| `fCombatViewPathDistanceMax` | Combat des PNJ, regard : distance maximum des chemins | 256 | `Project76Profile.exe+8007FE0` |  |
| `fCombatViewPathDistanceMin` | Combat des PNJ, regard : distance minimum des chemins | 128 | `Project76Profile.exe+8007FC0` |  |
| `fCombatViewPathLookAheadTime` | Combat des PNJ, regard, chemins : durée vers l'avant | 1 | `Project76Profile.exe+8008000` |  |
| `fCombatViewPathUpdateTime` | Combat des PNJ, regard, chemins : durée de mise à jour | 0.1 | `Project76Profile.exe+8008020` |  |
| `fCombatViewPathWaitTimeMax` | Combat des PNJ, regard, chemins : durée maximum d'attente | 5 | `Project76Profile.exe+8007FA0` |  |
| `fCombatViewPathWaitTimeMin` | Combat des PNJ, regard, chemins : durée minimum d'attente | 2.5 | `Project76Profile.exe+8007F80` |  |
| [[fCombatViewTargetLastSeenTimeLimit]] | Combat des PNJ, regard, cible : limite de durée la dernière fois déjà vue | 5 | `Project76Profile.exe+8007EC0` |  |
| [[fCorpseHighlightingDistanceMax]] | Corps : distance maximum de surbrillance | 2100 | `Project76Profile.exe+800C400` |  |
| [[fCorpseHighlightPollingDelayMs]] | Corps, surbrillance : délai de « Polling », en millisecondes | 0.5 | `Project76Profile.exe+8033AE0` |  |
| `fCoverEvaluationLastSeenExpireTime` | À couvert, vérification, délai avant abandon la dernière fois déjà vue : durée | 5 | `Project76Profile.exe+800F290` | Peut-être |
| `fCreatureDefaultTurningSpeed` | Créatures : vitesse par défaut de virage | 45 | `Project76Profile.exe+8011A70` | Peut-être |
| `fDeadReactionDistance` | Mort : distance de réaction | 400 | `Project76Profile.exe+7FFDB68` |  |
| `fDeathDecayCorpseSeconds` | Mort, corps : atténuation, en secondes | 1200 | `Project76Profile.exe+80180D0` | Peut-être |
| [[fDebugTextMaxDrawDistance\|fDebugTextMaxDrawDistance:Actor]] | Personnages, tests, texte : distance d'affichage maximum | 1500 | `Project76Profile.exe+8039B80` |  |
| `fDecayCorpseCleanUpDuration` | Atténuation, corps : durée de suppression | 10 | `Project76Profile.exe+80173D0` | Peut-être |
| `fDecayCorpseCleanUpLargeClusterRadius` | Atténuation, corps, suppression : rayon du groupe grand | 4096 | `Project76Profile.exe+8017370` | Peut-être |
| `fDecayCorpseCleanUpSmallClusterRadius` | Atténuation, corps, suppression : rayon du groupe faible | 1000 | `Project76Profile.exe+8017310` | Peut-être |
| `fDecayCorpseCleanUpVisibilityDistance` | Atténuation, corps, suppression : distance de visibilité | 2000 | `Project76Profile.exe+80173F0` | Peut-être |
| `fDecayCorpseCleanUpWeightForLifetime` | Atténuation, corps, pour durée : poids de suppression | 0.5 | `Project76Profile.exe+8017410` | Peut-être |
| `fDecayCorpseCleanUpWeightForProximityToPlayers` | Atténuation, corps : poids de suppression pour de près vers le joueur | 0.1 | `Project76Profile.exe+8017470` | Peut-être |
| `fDecayCorpseCleanUpWeightForRespawning` | Atténuation, corps : poids de suppression pour réapparition | 0.2 | `Project76Profile.exe+8017430` | Peut-être |
| `fDetectionCombatNonTargetDistanceMult` | Détection, en combat sans la cible : multiplicateur de distance | 0.75 | `Project76Profile.exe+7FFB7E8` |  |
| `fDirectionDeadZone` | Zone morte de direction | 0.025 | `Project76Profile.exe+8060AD8` |  |
| `fDistanceExteriorReactCombat` | En extérieur, réaction, en combat : distance | 600 | `Project76Profile.exe+7FFD9A8` | Peut-être |
| [[fDistanceFadeActorAutoLoadDoor]] | Personnages, chargement automatique, portes : atténuation de distance | 150 | `Project76Profile.exe+8019A50` |  |
| `fDistanceInteriorReactCombat` | En intérieur, réaction, en combat : distance | 300 | `Project76Profile.exe+7FFD9C8` | Peut-être |
| `fEnemyNPCMarkerMaxDistance` | Ennemis, PNJ : distance maximum des repères | 3000 | `Project76Profile.exe+80239C0` |  |
| `fEssentialCompanionDeathTime` | Compagnons indispensable : durée de la mort | 10 | `Project76Profile.exe+8018F50` |  |
| `fEWS_SpawnSelectionWeight_CoverNode` | Vagues d'ennemis, apparition, à couvert, points : poids de choix | 1 | `Project76Profile.exe+7FD0620` | Peut-être |
| `fEWSActorCap_AllocationCurve` | Vagues d'ennemis, personnages, limite : courbe de « Allocation » | 0.2 | `Project76Profile.exe+7FD06A0` | Peut-être |
| `fEWSActorCap_FlatBonus` | Vagues d'ennemis, personnages, limite : bonus à plat | 0 | `Project76Profile.exe+7FD06E0` | Peut-être |
| `fEWSActorCap_IncreasePerPlayer` | Vagues d'ennemis, personnages, par joueur : hausse de limite | 3.5 | `Project76Profile.exe+7FD06C0` | Peut-être |
| `fFleeDistanceExterior` | En extérieur : distance de fuite | 5000 | `Project76Profile.exe+8010E90` |  |
| [[fFleeDistanceInterior]] | En intérieur : distance de fuite | 3000 | `Project76Profile.exe+8010EB0` |  |
| `fFleeDoneDistanceExterior` | Fuite, en extérieur : distance de fin | 2500 | `Project76Profile.exe+8010ED0` |  |
| [[fFleeDoneDistanceInterior]] | Fuite, en intérieur : distance de fin | 600 | `Project76Profile.exe+8010EF0` |  |
| `fFleeIsSafeTimer` | Fuite : minuteur sûre d'état | 30 | `Project76Profile.exe+7FFD9E8` |  |
| `fFlyingActorDefaultTurningSpeed` | Vol, personnages : vitesse par défaut de virage | 1.5708 | `Project76Profile.exe+7FFD868` |  |
| `fFollowerSpacingAtDoors` | Espace des compagnons sur les portes | 200 | `Project76Profile.exe+7FFE768` |  |
| `fFollowingCompanionFailsAtDistanceRatio` | Suivi, compagnons : coefficient d'échec sur distance | 2 | `Project76Profile.exe+802DD48` |  |
| `fFurnitureScaleAnimDurationNPC` | Meubles, échelle, PNJ : durée des animations | 0.5 | `Project76Profile.exe+7FFEBE8` |  |
| `fHorseMaxUpwardPitch` | Monture (reste de Skyrim) : inclinaison maximum vers le haut | 25 | `Project76Profile.exe+8066028` |  |
| `fHorseMountOffsetX` | Monture (reste de Skyrim) : décalage de la monture, axe X | -63.479 | `Project76Profile.exe+8017A90` | Peut-être |
| `fHorseMountOffsetY` | Monture (reste de Skyrim) : décalage de la monture, axe Y | 0 | `Project76Profile.exe+8017AB0` | Peut-être |
| `fHostileActorExteriorDistance` | Ennemis, personnages : distance en extérieur | 1500 | `Project76Profile.exe+8018870` |  |
| `fHostileActorInteriorDistance` | Ennemis, personnages : distance en intérieur | 1000 | `Project76Profile.exe+8018850` |  |
| `fHostileFlyingActorExteriorDistance` | Ennemis, vol, personnages : distance en extérieur | 7500 | `Project76Profile.exe+8018890` |  |
| `fIdleMarkerAngleTolerance` | Animations d'attente, repères : marge d'erreur d'angle | 1 | `Project76Profile.exe+7FFE8A8` |  |
| [[fJumpFallHeightExponentNPC]] | Dégâts de chute d'un PNJ : puissance du calcul (plus grand = les grandes chutes font bien plus mal) | 1.65 | `Project76Profile.exe+8017770` |  |
| [[fJumpFallHeightMinNPC]] | Hauteur de chute sans dégâts pour un PNJ, en unités du jeu | 450 | `Project76Profile.exe+8017750` |  |
| [[fJumpFallHeightMultNPC]] | Dégâts de chute d'un PNJ : multiplie la hauteur au-dessus du minimum, avant la puissance | 0.1 | `Project76Profile.exe+8017790` |  |
| `fLeveledActorMultEasy` | Niveau : multiplicateur facile des personnages | 0.5 | `Project76Profile.exe+7FD35F8` |  |
| `fLeveledActorMultHard` | Niveau : multiplicateur strict des personnages | 1 | `Project76Profile.exe+7FD3638` | Peut-être |
| `fLeveledActorMultMedium` | Niveau : multiplicateur moyen des personnages | 0.7 | `Project76Profile.exe+7FD3618` | Peut-être |
| `fLeveledActorMultVeryHard` | Niveau : multiplicateur très strict des personnages | 1 | `Project76Profile.exe+7FD3658` | Peut-être |
| `fMagickaReturnBase` | Magie : retour de base | 0.75 | `Project76Profile.exe+801D598` | Peut-être |
| `fMagickaReturnMult` | Magie : multiplicateur de retour | 0.02 | `Project76Profile.exe+801D5B8` | Peut-être |
| `fMagicTargetLocationExtraLargeActorRadius:Gameplay` | Jeu, effets magiques, cible, lieu : rayon en plus des personnages grands | 256 | `Project76Profile.exe+804B598` |  |
| `fMagicTargetLocationNormalActorRadius:Gameplay` | Jeu, effets magiques, cible, lieu : rayon des personnages normals | 32 | `Project76Profile.exe+804B578` |  |
| `fMaxActorVegetationCollisionDistance:General` | Général, personnages, végétation : distance maximum des collisions | 1500 | `Project76Profile.exe+804E348` |  |
| `fMaxPathLookAtPointDist:HeadTracking` | Regard des personnages, chemins : distance maximum de regard sur points | 512 | `Project76Profile.exe+805C5A0` |  |
| `fMaxSandboxRescanSeconds` | Vie libre des PNJ : « Rescan » maximum, en secondes | 6 | `Project76Profile.exe+7FFE108` |  |
| `fMinDistanceUseHorse` | Utilisation, monture : distance minimum | 10000 | `Project76Profile.exe+8017A70` | Peut-être |
| [[fMinPathLookAtPointDist\|fMinPathLookAtPointDist:HeadTracking]] | Regard des personnages, chemins : distance minimum de regard sur points | 128 | `Project76Profile.exe+805C580` |  |
| `fMinSandboxRescanSeconds` | Vie libre des PNJ : « Rescan » minimum, en secondes | 3 | `Project76Profile.exe+7FFE0E8` |  |
| [[fNearbyCorpseCheckCooldownTimeSeconds]] | De près, corps, vérification : durée de temps de repos, en secondes | 0.5 | `Project76Profile.exe+800C420` |  |
| `fNotVisibleNavmeshMoveDist:Actor` | Personnages, surfaces de déplacement : distance de déplacement sans visibilité | 2048 | `Project76Profile.exe+805C870` |  |
| `fNPCBaseMagickaMult` | PNJ : multiplicateur de base de la magie | 0.2 | `Project76Profile.exe+8017EF0` | Peut-être |
| `fNPCGeneticVariation` | PNJ : écart de « Genetic » | 0.5 | `Project76Profile.exe+7FF73C0` | Peut-être |
| `fPathLookAtPointTime:HeadTracking` | Regard des personnages, chemins des PNJ : durée de regard sur points | 2 | `Project76Profile.exe+805C5C0` |  |
| `fPCBaseMagickaMult` | PC : multiplicateur de base de la magie | 0.5 | `Project76Profile.exe+8017ED0` | Peut-être |
| `fPlayerCombatMusicDistance` | Joueur, en combat : distance de la musique | 3000 | `Project76Profile.exe+801A7B0` |  |
| `fPlayerCoverMoveHeightCheck` | Joueur, à couvert, vérification : hauteur de déplacement | 32 | `Project76Profile.exe+8013750` | Peut-être |
| `fPlayerCoverPeekBufferDistance` | Joueur, à couvert, coup d'œil hors de l'abri : distance de réserve | 4 | `Project76Profile.exe+80136D0` | Peut-être |
| `fPlayerCoverPeekIntervalDistance` | Joueur, à couvert, coup d'œil hors de l'abri : distance de rythme | 8 | `Project76Profile.exe+80136B0` | Peut-être |
| `fPlayerCoverPeekLOFDistance` | Joueur, à couvert, coup d'œil hors de l'abri : distance de ligne de vue | 256 | `Project76Profile.exe+8013690` | Peut-être |
| `fPlayerCoverPeekMaxMovementDistance` | Joueur, à couvert, coup d'œil hors de l'abri : distance maximum de déplacement | 16 | `Project76Profile.exe+8013730` | Peut-être |
| [[fPlayerCoverPeekTime]] | Joueur, à couvert : durée de coup d'œil hors de l'abri | 0.25 | `Project76Profile.exe+8013670` |  |
| `fPlayerGreetingSameActorTimer` | Joueur, salutation : minuteur des personnages identique | 3 | `Project76Profile.exe+7FFEA68` |  |
| `fPlayerTargetCombatDistance` | Joueur, cible : distance en combat | 3000 | `Project76Profile.exe+800EE70` | Peut-être |
| `fQPSpawnTeammateMaxDist` | Jeu rapide, apparition : distance maximum de l'équipe | 2000 | `Project76Profile.exe+801A8D0` | Peut-être |
| `fQPSpawnTeammateMinDist` | Jeu rapide, apparition : distance minimum de l'équipe | 500 | `Project76Profile.exe+801A8B0` | Peut-être |
| `fQPSpawnTeammateScore` | Jeu rapide, apparition : note de l'équipe | 2 | `Project76Profile.exe+801A890` | Peut-être |
| `fQuickplayMatchSearchTimeOut:Quickplay` | Quickplay, jeu rapide, partie : délai avant abandon de recherche | 180 | `Project76Profile.exe+8043728` | Peut-être |
| `fRangingCompanionFailsAtDistanceRatio` | Portée, compagnons : coefficient d'échec sur distance | 5 | `Project76Profile.exe+7FCDBE8` |  |
| [[fRangingSearchDistanceSC]] | Portée, « SC » : distance de recherche | 760 | `Project76Profile.exe+7FCDA48` |  |
