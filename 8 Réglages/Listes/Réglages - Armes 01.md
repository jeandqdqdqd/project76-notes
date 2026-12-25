---
type: "liste"
---
# Réglages - Armes 01

Retour : [[Réglages - Armes]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `bCombatFurnitureShouldReload` | Combat des PNJ, meubles. Option : rechargement demandé (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8002260` |  |
| `bDisableExplosionLimbDamage` | Explosions. Désactive : les membres blessés (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8013C30` | Peut-être |
| `bWeaponConditionDamage` | Armes. Option : dégâts d'état (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80127B0` | Peut-être |
| [[fActionPointsAttackWeaponBase]] | Attaque puissante : PA de base, avant fPowerAttackActionPointsPenalty | 7 | `Project76Profile.exe+8014D50` |  |
| [[fActionPointsAttackWeaponMult]] | Attaque puissante : PA ajoutés selon le poids de l'arme, avant fPowerAttackActionPointsPenalty | 0.1 | `Project76Profile.exe+8014D70` |  |
| `fActionPointsReload` | Points d'action (PA) : rechargement | 10 | `Project76Profile.exe+802C540` | Peut-être |
| `fActionPointsRunAndGunMult` | Multiplie le coût en PA des attaques hors VATS (0 = gratuites dans ce calcul) | 0 | `Project76Profile.exe+802C6A8` |  |
| `fActionPointsSwitchWeapon` | Points d'action (PA), changement : les armes | 10 | `Project76Profile.exe+802C560` | Peut-être |
| `fActionPointsToggleWeaponDrawn` | Points d'action (PA), changement, armes : le rendu | 10 | `Project76Profile.exe+802C580` | Peut-être |
| `fActorWeaponDesirabilityDamageMult` | Personnages, armes, intérêt d'un choix : multiplicateur de dégâts | 0.5 | `Project76Profile.exe+80175F0` | Peut-être |
| `fActorWeaponDesirabilitySkillMult` | Personnages, armes, intérêt d'un choix : multiplicateur des compétences | 10 | `Project76Profile.exe+8017610` | Peut-être |
| `fAggroRadiusViolatedCheckProjectileDistance` | Agressivité, rayon, dépassement, vérification : distance des projectiles | 384 | `Project76Profile.exe+7FFDF68` |  |
| `fAggroRadiusViolatedCheckProjectileTime` | Agressivité, rayon, dépassement, vérification : durée des projectiles | 0.1 | `Project76Profile.exe+7FFDF48` |  |
| `fAIDistanceTeammateDrawWeapon` | PNJ, équipe, arme sortie : distance | 2000 | `Project76Profile.exe+7FFCE88` |  |
| `fAIExplosiveWeaponDamageMult` | PNJ, explosions, armes : multiplicateur de dégâts | 1 | `Project76Profile.exe+8013C90` | Peut-être |
| `fAIExplosiveWeaponRangeMult` | PNJ, explosions, armes : multiplicateur de portée | 1 | `Project76Profile.exe+8013CB0` | Peut-être |
| `fAimAssistADSMultiplierFriction` | Aide à la visée, frottement : multiplicateur de visée dans le viseur | 1 | `Project76Profile.exe+8015290` |  |
| `fAimAssistADSMultiplierInnerConeAngleDegrees` | Aide à la visée, visée dans le viseur, multiplicateur, côté intérieur : angle de cône, en degrés | 1 | `Project76Profile.exe+8015210` |  |
| `fAimAssistADSMultiplierOuterConeAngleDegrees` | Aide à la visée, visée dans le viseur, multiplicateur, côté extérieur : angle de cône, en degrés | 1 | `Project76Profile.exe+8015230` |  |
| `fAimAssistADSSnapConeAngleDegrees` | Aide à la visée, visée dans le viseur, alignement : angle de cône, en degrés | 0 | `Project76Profile.exe+8015170` |  |
| `fAimAssistADSSnapSeconds` | Aide à la visée, visée dans le viseur : alignement, en secondes | 0 | `Project76Profile.exe+8015150` |  |
| `fAimAssistBulletBendingConeAngleDegrees` | Aide à la visée, munitions, « Bending » : angle de cône, en degrés | 3 | `Project76Profile.exe+80151B0` |  |
| `fAimAssistInnerConeAngleDegrees` | Aide à la visée, côté intérieur : angle de cône, en degrés | 3 | `Project76Profile.exe+8015030` |  |
| `fAimAssistOuterConeAngleDegrees` | Aide à la visée, côté extérieur : angle de cône, en degrés | 25 | `Project76Profile.exe+8015050` |  |
| `fAimCrippleWobbleIronSightMult` | Visée, membres blessés, balancement : multiplicateur de visée dans le viseur | 0.1 | `Project76Profile.exe+8014F10` |  |
| `fAimCrippleWobbleScopeMult` | Visée, membres blessés, balancement : multiplicateur du zoom | 0.1 | `Project76Profile.exe+8014F30` |  |
| `fAIMeleeWeaponMult` | PNJ, au corps à corps : multiplicateur des armes | 2 | `Project76Profile.exe+800EC50` | Peut-être |
| [[fAimModelAIAccuracyConeMaxExtentOffsetMax]] | Visée de l'arme, PNJ, précision, cône : décalage maximum d'étendue | 0 | `Project76Profile.exe+8036400` |  |
| [[fAimModelAIAccuracyConeMaxExtentOffsetMin]] | Visée de l'arme, PNJ, précision, cône : décalage maximum minimum d'étendue | 10 | `Project76Profile.exe+80363E0` |  |
| [[fAimModelAIAccuracyConeMinExtentOffsetMax]] | Visée de l'arme, PNJ, précision, cône : décalage minimum maximum d'étendue | 0 | `Project76Profile.exe+80363C0` |  |
| [[fAimModelAIAccuracyConeMinExtentOffsetMin]] | Visée de l'arme, PNJ, précision, cône : décalage minimum d'étendue | 5 | `Project76Profile.exe+80363A0` |  |
| `fAimModelAIIronSightsConeMult` | Visée de l'arme, PNJ, visée dans le viseur : multiplicateur de cône | 0.3 | `Project76Profile.exe+8036380` |  |
| `fAimModelConeIronsightsMultipleCrippledLimbMult` | Visée de l'arme, cône, visée dans le viseur, membres blessés groupés : multiplicateur des membres | 1 | `Project76Profile.exe+80133B0` |  |
| `fAimModelConeIronSightsSingleCrippledLimbMult` | Visée de l'arme, cône, visée dans le viseur, membres blessés seuls : multiplicateur des membres | 1 | `Project76Profile.exe+8013390` |  |
| `fAimModelConePerceptionCrippledLimbMult` | Visée de l'arme, cône, perception, membres blessés : multiplicateur des membres | 1.5 | `Project76Profile.exe+8013490` |  |
| [[fAimModelFireConeAngleLimitMax]] | Visée de l'arme, tir, cône : limite maximum d'angle | 30 | `Project76Profile.exe+8036460` |  |
| [[fAimModelFireConeAngleLimitMin]] | Visée de l'arme, tir, cône : limite minimum d'angle | 20 | `Project76Profile.exe+8036440` |  |
| `fAimModelMaxConeMultipleCrippledLimbMult` | Visée de l'arme, cône, membres blessés groupés : multiplicateur maximum des membres | 3 | `Project76Profile.exe+8013370` |  |
| `fAimModelMaxConeSingleCrippledLimbMult` | Visée de l'arme, cône, membres blessés seuls : multiplicateur maximum des membres | 1.5 | `Project76Profile.exe+8013350` |  |
| `fAimModelMinConeMultipleCrippledLimbMult` | Visée de l'arme, cône, membres blessés groupés : multiplicateur minimum des membres | 3 | `Project76Profile.exe+8013330` |  |
| `fAimModelMinConeSingleCrippledLimbMult` | Visée de l'arme, cône, membres blessés seuls : multiplicateur minimum des membres | 1.5 | `Project76Profile.exe+8013310` |  |
| `fAimModelPlayer3rdSightsConeMultMin` | Visée de l'arme, joueur, « rd » : multiplicateur de cône minimum (n° 3) | 0.2 | `Project76Profile.exe+8036420` | Peut-être |
| [[fAimModelPlayerMovementIronSightsConeMult]] | Visée de l'arme, joueur, déplacement, visée dans le viseur : multiplicateur de cône | 0 | `Project76Profile.exe+80132F0` |  |
| `fAimModelRecoilArcDegMultipleCrippledLimbMult` | Visée de l'arme, recul, arc, membres blessés groupés : multiplicateur des membres, en degrés | 1.5 | `Project76Profile.exe+80133F0` |  |
| `fAimModelRecoilArcDegSingleCrippledLimbMult` | Visée de l'arme, recul, arc, membres blessés seuls : multiplicateur des membres, en degrés | 1 | `Project76Profile.exe+80133D0` |  |
| `fAimModelRecoilMaxDegMultipleCrippledLimbMult` | Visée de l'arme, recul, membres blessés groupés : multiplicateur maximum des membres, en degrés | 2 | `Project76Profile.exe+8013470` |  |
| `fAimModelRecoilMaxDegSingleCrippledLimbMult` | Visée de l'arme, recul, membres blessés seuls : multiplicateur maximum des membres, en degrés | 1.5 | `Project76Profile.exe+8013450` |  |
| `fAimModelRecoilMaxYawDeg` | Visée de l'arme : rotation gauche-droite maximum du recul, en degrés | 5 | `Project76Profile.exe+8036300` |  |
| `fAimModelRecoilMinDegMultipleCrippledLimbMult` | Visée de l'arme, recul, membres blessés groupés : multiplicateur minimum des membres, en degrés | 2 | `Project76Profile.exe+8013430` |  |
| `fAimModelRecoilMinDegSingleCrippledLimbMult` | Visée de l'arme, recul, membres blessés seuls : multiplicateur minimum des membres, en degrés | 1.5 | `Project76Profile.exe+8013410` |  |
| [[fAimModelRecoilRunawayExp]] | Visée de l'arme, recul : expérience de fuite | 3 | `Project76Profile.exe+80362C0` |  |
| [[fAimModelRecoilSpringForce]] | Visée de l'arme, recul : force d'effet ressort | 3000 | `Project76Profile.exe+8036320` |  |
| [[fAimStabilityCrouchedScopeMult]] | Multiplie la stabilité de visée du joueur dans une posture précise (accroupi avec une lunette, supposé) | 1.05 | `Project76Profile.exe+8014E70` |  |
| `fAIPowerAttackRecoilBonus` | PNJ, attaque puissante : bonus du recul | 10 | `Project76Profile.exe+8010050` | Peut-être |
| `fAIRangedWeaponMult` | PNJ, à distance : multiplicateur des armes | 5 | `Project76Profile.exe+800ECB0` | Peut-être |
| `fAITeammateKeepWeaponDrawnAfterCombatTimer` | PNJ, équipe, maintien, armes : minuteur du rendu après en combat | 20 | `Project76Profile.exe+7FFCEA8` |  |
| `fAIUseWeaponAimDelaySeconds` | PNJ, utilisation, armes : délai de visée, en secondes | 1.2 | `Project76Profile.exe+7FFDC48` |  |
| `fAIUseWeaponAlwaysHitAimTimeoutSeconds` | PNJ, utilisation, armes, dans tous les cas, impact : délai avant abandon de visée, en secondes | 7 | `Project76Profile.exe+7FFDBE8` | Peut-être |
| `fAIUseWeaponAnimationTimeoutSeconds` | PNJ, utilisation, armes : délai avant abandon des animations, en secondes | 10 | `Project76Profile.exe+7FFDBC8` |  |
| `fAIUseWeaponDistance` | PNJ, utilisation : distance des armes | 15000 | `Project76Profile.exe+7FFDC08` | Peut-être |
| [[fAIUseWeaponToleranceDegrees]] | PNJ, utilisation : marge d'erreur des armes, en degrés | 70 | `Project76Profile.exe+7FFDC28` |  |
| `fArrowBounceBlockPercentage` | Arc et flèches, rebond : parade, en pourcentage | 0.95 | `Project76Profile.exe+8012A90` | Peut-être |
| [[fArrowBounceLinearSpeed]] | Arc et flèches : vitesse linéaire de rebond | 0.1 | `Project76Profile.exe+8012A70` |  |
| `fArrowBounceRotateSpeed` | Arc et flèches, rebond : vitesse de rotation | 7.5 | `Project76Profile.exe+8012A50` | Peut-être |
| [[fArrowBowFastMult]] | Arc : vitesse d'arme considérée comme rapide (perte de vitesse maximum pour la flèche) | 1 | `Project76Profile.exe+8012B30` |  |
| [[fArrowBowMinTime]] | Arc : temps avant que la puissance commence à monter, en secondes | 0.8 | `Project76Profile.exe+8012B10` |  |
| [[fArrowBowSlowMult]] | Arc : vitesse d'arme considérée comme lente (pas de perte de vitesse pour la flèche) | 0.5 | `Project76Profile.exe+8012B50` |  |
| `fArrowFakeMass` | Arc et flèches : masse de remplaçant | 0.25 | `Project76Profile.exe+8011410` | Peut-être |
| `fArrowGravityBase` | Arc et flèches : la trajectoire de base | 0.3 | `Project76Profile.exe+8012AB0` | Peut-être |
| `fArrowGravityMin` | Arc et flèches : la trajectoire minimum | 0.05 | `Project76Profile.exe+8012AF0` | Peut-être |
| `fArrowGravityMult` | Arc et flèches : multiplicateur de la trajectoire | 0.002 | `Project76Profile.exe+8012AD0` | Peut-être |
| `fArrowMaxDistance` | Arc et flèches : distance maximum | 2000 | `Project76Profile.exe+8011550` | Peut-être |
| [[fArrowMinBowVelocity]] | Arc : part de la vitesse de la flèche gardée avec l'arc le plus rapide | 0.7 | `Project76Profile.exe+8012BD0` |  |
| [[fArrowMinDistanceForTrails]] | Arc et flèches, traînée : distance minimum | 300 | `Project76Profile.exe+8012C30` |  |
| [[fArrowMinPower]] | Arc : puissance d'un tir lâché tout de suite (1 = pleine puissance) | 0.35 | `Project76Profile.exe+8012B90` |  |
| `fArrowMinSpeedForTrails` | Arc et flèches : vitesse minimum pour la traînée | 1500 | `Project76Profile.exe+8012C10` |  |
| [[fArrowMinVelocity]] | Arc : part de la vitesse maximum gardée par une flèche tirée à la puissance minimum | 0.2 | `Project76Profile.exe+8012BB0` |  |
| `fArrowOptimalDistance` | Arc et flèches : distance idéale | 1000 | `Project76Profile.exe+8011530` | Peut-être |
| `fArrowSpeedMult` | Arc et flèches : multiplicateur de vitesse | 1500 | `Project76Profile.exe+8012A10` | Peut-être |
| [[fArrowWeakGravity]] | Gravité d'une flèche tirée sans puissance (plus grand = elle tombe plus vite) | 1.75 | `Project76Profile.exe+8012BF0` |  |
| [[fArrowWobbleAmplitude]] | Flèche : taille du tremblement au départ | 0.1 | `Project76Profile.exe+7FE2B48` |  |
| [[fArrowWobbleCurve]] | Flèche : façon dont le tremblement diminue (plus grand = plus régulier) | 1 | `Project76Profile.exe+7FE2B08` |  |
| [[fArrowWobbleDuration]] | Flèche : durée du tremblement, multipliée par la force du tir | 1 | `Project76Profile.exe+7FE2B28` |  |
| [[fArrowWobblePeriod]] | Flèche : durée d'un aller-retour du tremblement, en secondes | 0.05 | `Project76Profile.exe+7FE2B68` |  |
| [[fAttachedArrowAgeMax]] | Liaison, flèches : l'âge maximum | 10 | `Project76Profile.exe+7FD3678` |  |
| `fAutomaticWeaponBurstCooldownTime` | Armes automatique, rafale : durée de temps de repos | 1 | `Project76Profile.exe+8012750` | Peut-être |
| `fAutomaticWeaponBurstFireTime` | Armes automatique, rafale : durée de tir | 1 | `Project76Profile.exe+8012730` | Peut-être |
| `fBlockAmountWeaponMult` | Parade, nombre : multiplicateur des armes | 1 | `Project76Profile.exe+8012830` | Peut-être |
| [[fBlockWeaponBase]] | Blocage avec une arme : base fixe ajoutée au résultat | 1 | `Project76Profile.exe+8014A70` |  |
| [[fBlockWeaponScaling]] | Blocage avec une arme : part qui dépend de la valeur de blocage | 0.2 | `Project76Profile.exe+8014A90` |  |
| [[fBowDrawTime]] | Arc : temps pour tendre l'arc à fond, en secondes (divisé par la vitesse de l'arme) | 1.6667 | `Project76Profile.exe+8012B70` |  |
| `fBowHoldTimer` | Arc et flèches : minuteur de maintien | 0.8 | `Project76Profile.exe+7FFDA08` | Peut-être |
| `fBowZoomActionPointsDrainMult` | Arc et flèches, zoom, points d'action (PA) : multiplicateur de perte | 15 | `Project76Profile.exe+8017B50` |  |
| `fBowZoomActionPointsRegenDelay` | Arc et flèches, zoom, points d'action (PA) : délai de récupération | 0 | `Project76Profile.exe+8017B70` |  |
| [[fCombatAcquireTurretFindAmmoDistance]] | Combat des PNJ, acquisition, tourelles, recherche : distance des munitions | 384 | `Project76Profile.exe+800B1C0` |  |
| [[fCombatAcquireWeaponFindAmmoDistance]] | Combat des PNJ, ramassage d'une arme, recherche : distance des munitions | 384 | `Project76Profile.exe+800B180` |  |
| `fCombatAcquireWeaponMeleeScoreMult` | Combat des PNJ, ramassage d'une arme, au corps à corps : multiplicateur de note | 0.5 | `Project76Profile.exe+800B160` |  |
| `fCombatAdjustRangeAngleTargetAimCone` | Combat des PNJ, correction, portée, angle, cible : cône de visée | 2.5 | `Project76Profile.exe+8003960` |  |
| [[fCombatAimProjectileAdjacentLocationDistance]] | Combat des PNJ, visée, projectiles : distance du lieu voisine | 384 | `Project76Profile.exe+8007D00` |  |
| [[fCombatAimProjectileBlockedPartialTime]] | Combat des PNJ, visée, projectiles : durée partielle de parade | 0.75 | `Project76Profile.exe+8007C40` |  |
| [[fCombatAimProjectileBlockedTime]] | Combat des PNJ, visée, projectiles : durée de parade | 1.5 | `Project76Profile.exe+8007C20` |  |
| `fCombatAimProjectileDestructibleExplosionMinDamage` | Combat des PNJ, visée, projectiles, objets destructibles : dégâts minimum des explosions | 30 | `Project76Profile.exe+8007DC0` |  |
| `fCombatAimProjectileDestructibleMaxDamage` | Combat des PNJ, visée, projectiles : dégâts maximum des objets destructibles | 500 | `Project76Profile.exe+8007DA0` |  |
| `fCombatAimProjectileDestructibleMinDistance` | Combat des PNJ, visée, projectiles : distance minimum des objets destructibles | 512 | `Project76Profile.exe+8007D80` |  |
| [[fCombatAimProjectileGroundMinRadius]] | Combat des PNJ, visée, projectiles : rayon minimum du sol | 128 | `Project76Profile.exe+8007C60` |  |
| `fCombatAimProjectileLOSCheckTime` | Combat des PNJ, visée, projectiles, ligne de vue : durée de vérification | 0.5 | `Project76Profile.exe+8007E60` |  |
| [[fCombatAimProjectileSuppressiveFireHitFraction]] | Combat des PNJ, visée, projectiles, tir de couverture : coefficient d'impact | 0.5 | `Project76Profile.exe+8007D20` |  |
| `fCombatAimProjectileSuppressiveFireLastVisibleHeightMult` | Combat des PNJ, visée, projectiles, tir de couverture, visibilité la dernière fois : multiplicateur de hauteur | 0.5 | `Project76Profile.exe+8007D60` |  |
| [[fCombatAimProjectileSuppressiveFirePullbackDistance]] | Combat des PNJ, visée, projectiles, tir de couverture : distance de « Pullback » | 16 | `Project76Profile.exe+8007D40` |  |
| `fCombatAimProjectileUpdateDistanceMax` | Combat des PNJ, visée, projectiles : distance maximum de mise à jour | 512 | `Project76Profile.exe+8007E00` |  |
| `fCombatAimProjectileUpdateDistanceMin` | Combat des PNJ, visée, projectiles : distance minimum de mise à jour | 256 | `Project76Profile.exe+8007DE0` |  |
| `fCombatAimProjectileUpdateTimeMax` | Combat des PNJ, visée, projectiles : durée maximum de mise à jour | 0.25 | `Project76Profile.exe+8007E40` |  |
| `fCombatAimProjectileUpdateTimeMin` | Combat des PNJ, visée, projectiles : durée minimum de mise à jour | 0 | `Project76Profile.exe+8007E20` |  |
| `fCombatAimProjectileVarianceFeetMult` | Combat des PNJ, visée, projectiles, écart : multiplicateur des pas | 0.5 | `Project76Profile.exe+8007CC0` | Peut-être |
| `fCombatAimProjectileVarianceHeadMult` | Combat des PNJ, visée, projectiles, écart : multiplicateur de la tête | 0.33 | `Project76Profile.exe+8007C80` | Peut-être |
| `fCombatAimProjectileVarianceLocationMult` | Combat des PNJ, visée, projectiles, écart : multiplicateur du lieu | 1 | `Project76Profile.exe+8007CE0` |  |
| `fCombatAimProjectileVarianceTorsoMult` | Combat des PNJ, visée, projectiles, écart : multiplicateur du corps | 0.75 | `Project76Profile.exe+8007CA0` | Peut-être |
| [[fCombatAreaStandardCheckViewConeAngle]] | Combat des PNJ, zone, vérification normal, regard : angle de cône | 10 | `Project76Profile.exe+800B3C0` |  |
| `fCombatAreaStandardCheckViewConeDistanceMax` | Combat des PNJ, zone, vérification normal, regard : distance maximum de cône | 4096 | `Project76Profile.exe+800B400` |  |
| [[fCombatAreaStandardCheckViewConeDistanceMin]] | Combat des PNJ, zone, vérification normal, regard : distance minimum de cône | 1024 | `Project76Profile.exe+800B3E0` |  |
| `fCombatBlockChanceWeaponMult` | Combat des PNJ, parade, chance : multiplicateur des armes | 0.25 | `Project76Profile.exe+8001380` |  |
| [[fCombatBoundWeaponDPSBonus]] | Combat des PNJ, limite, armes : bonus des dégâts par seconde | 100000 | `Project76Profile.exe+8013270` |  |
| [[fCombatChargingSideswipePosAngleSpread]] | Combat des PNJ, charge, sur le côté, position : précision d'angle | 15 | `Project76Profile.exe+80046A0` |  |
| `fCombatCircleViewConeAngle` | Combat des PNJ, tourner autour de la cible, regard : angle de cône | 150 | `Project76Profile.exe+8002B80` |  |
| `fCombatCoverFlankTargetAimCone` | Combat des PNJ, à couvert, contournement, cible : cône de visée | 30 | `Project76Profile.exe+80062A0` |  |
| `fCombatCoverFlankTargetAimConeOffset` | Combat des PNJ, à couvert, contournement, cible, visée : décalage de cône | 10 | `Project76Profile.exe+80062C0` |  |
| `fCombatCoverSuppressiveFireSuppressorAngle` | Combat des PNJ, à couvert, tir de couverture : angle de silencieux | 30 | `Project76Profile.exe+8006600` |  |
| `fCombatCoverSuppressiveFireSuppressorDistance` | Combat des PNJ, à couvert, tir de couverture : distance de silencieux | 2560 | `Project76Profile.exe+80065E0` |  |
| `fCombatCoverSuppressiveFireSuppressorWaitTimeMax` | Combat des PNJ, à couvert, tir de couverture, silencieux : durée maximum d'attente | 1 | `Project76Profile.exe+8006680` |  |
| [[fCombatCoverSuppressiveFireSuppressorWaitTimeMin]] | Combat des PNJ, à couvert, tir de couverture, silencieux : durée minimum d'attente | 0.5 | `Project76Profile.exe+8006660` |  |
| `fCombatCoverWaitReloadClipPercentage` | Combat des PNJ, à couvert, rechargement, munitions : attente, en pourcentage | 0.75 | `Project76Profile.exe+8005720` |  |
| `fCombatCoverWaitReloadTimeThreshold` | Combat des PNJ, à couvert, attente, rechargement : seuil de durée | 2.5 | `Project76Profile.exe+8005740` |  |
| `fCombatCurrentWeaponAbsoluteMaxRangeMult` | Combat des PNJ, armes, portée en cours à ne pas dépasser maximum : multiplicateur | 1.25 | `Project76Profile.exe+800F5F0` | Peut-être |
| [[fCombatDeadActorHitConeMult]] | Combat des PNJ, mort, personnages, impact : multiplicateur de cône | 2 | `Project76Profile.exe+8010CF0` |  |
| `fCombatDisarmedFindBetterWeaponInitialTime` | Combat des PNJ, désarmement, recherche : durée au départ des armes meilleurs | 1 | `Project76Profile.exe+800F0B0` | Peut-être |
| `fCombatDisarmedFindBetterWeaponTime` | Combat des PNJ, désarmement, recherche : durée des armes meilleurs | 2.5 | `Project76Profile.exe+800F090` | Peut-être |
| `fCombatExplosionStaggerPowerThreshold` | Combat des PNJ, explosions, déséquilibre : seuil d'énergie | 0.25 | `Project76Profile.exe+80137D0` |  |
| `fCombatFindBetterWeaponTime` | Combat des PNJ, recherche : durée des armes meilleurs | 5 | `Project76Profile.exe+800F070` | Peut-être |
| [[fCombatFollowTargetAimConeAngle]] | Combat des PNJ, suivre la cible, visée : angle de cône | 120 | `Project76Profile.exe+800A940` |  |
| [[fCombatGrenadeBounceTimeMax]] | Grenade : temps de rebond maximum ; le jeu prend le milieu entre le minimum et le maximum | 5 | `Project76Profile.exe+8013CF0` |  |
| [[fCombatGrenadeBounceTimeMin]] | Grenade : temps de rebond minimum ; le jeu prend le milieu entre le minimum et le maximum | 0.5 | `Project76Profile.exe+8013CD0` |  |
| `fCombatHideCheckViewConeDistanceMax` | Combat des PNJ, se cacher, vérification, regard : distance maximum de cône | 4096 | `Project76Profile.exe+80008C0` |  |
| `fCombatHideCheckViewConeDistanceMin` | Combat des PNJ, se cacher, vérification, regard : distance minimum de cône | 1024 | `Project76Profile.exe+80008A0` |  |
| [[fCombatHitConeAngle]] | Combat des PNJ, impact : angle de cône | 35 | `Project76Profile.exe+8010CD0` |  |
| [[fCombatInventoryGrenadeEquipRange]] | Combat des PNJ, choix de l'équipement, grenades : portée d'équipement | 512 | `Project76Profile.exe+80083A0` |  |
| `fCombatInventoryMinEquipTimeWeapon` | Combat des PNJ, choix de l'équipement, armes : durée minimum d'équipement | 5 | `Project76Profile.exe+80082E0` | Peut-être |
| [[fCombatInventoryOptimalWeaponRangeDamagePercent]] | Combat des PNJ, choix de l'équipement, armes idéals : dégâts de portée, en pourcentage | 0.75 | `Project76Profile.exe+8008560` |  |
| `fCombatInventoryOptimalWeaponRangeMax` | Combat des PNJ, choix de l'équipement : portée maximum des armes idéals | 3072 | `Project76Profile.exe+8008580` |  |
| `fCombatInventoryOptimalWeaponRangeScopeMax` | Combat des PNJ, choix de l'équipement, zoom : portée maximum des armes idéals | 4096 | `Project76Profile.exe+80085A0` |  |
| `fCombatIronSightsDistance` | Combat des PNJ : distance de visée dans le viseur | 512 | `Project76Profile.exe+800F3F0` | Peut-être |
| `fCombatIronSightsRangeMult` | Combat des PNJ, visée dans le viseur : multiplicateur de portée | 5 | `Project76Profile.exe+800F410` | Peut-être |
| `fCombatMagicProjectileFiringArc` | Combat des PNJ, effets magiques, projectiles : arc de tir | 30 | `Project76Profile.exe+80072C0` |  |
| [[fCombatMaximumProjectileRange]] | Combat des PNJ : portée maximum des projectiles | 6400 | `Project76Profile.exe+8000460` |  |
| `fCombatPredictDamageExplosionAltDistance` | Combat des PNJ, prévision, dégâts : distance à part des explosions | 192 | `Project76Profile.exe+8013810` |  |
| `fCombatPredictDamageExplosionDistance` | Combat des PNJ, prévision, dégâts : distance des explosions | 64 | `Project76Profile.exe+80137F0` |  |
| [[fCombatProjectileGrenadeMaxRangeMult]] | Combat des PNJ, projectiles, grenades : multiplicateur de portée maximum | 1 | `Project76Profile.exe+8000660` |  |
| [[fCombatProjectileMaxRangeMult]] | Combat des PNJ, projectiles : multiplicateur de portée maximum | 0.9 | `Project76Profile.exe+8000640` |  |
| `fCombatProjectileMaxRangeOptimalMult` | Combat des PNJ, projectiles : multiplicateur idéal de portée maximum | 0.85 | `Project76Profile.exe+800F610` | Peut-être |
| [[fCombatRangedBowAimVariance]] | Combat des PNJ, à distance, flèches : écart de visée | 0.9 | `Project76Profile.exe+80023C0` |  |
| `fCombatRangedBowAttackChanceLastAttackBonus` | Combat des PNJ, à distance, flèches, attaque, chance : bonus d'attaque la dernière fois | 0.5 | `Project76Profile.exe+80022E0` |  |
| `fCombatRangedBowAttackChanceLastAttackBonusTime` | Combat des PNJ, à distance, flèches, attaque, chance, attaque la dernière fois : durée de bonus | 10 | `Project76Profile.exe+80022C0` |  |
| `fCombatRangedBowAttackChanceMax` | Combat des PNJ, à distance, flèches : chance maximum d'attaque | 1 | `Project76Profile.exe+80022A0` |  |
| `fCombatRangedBowAttackChanceMin` | Combat des PNJ, à distance, flèches : chance minimum d'attaque | 0.05 | `Project76Profile.exe+8002280` |  |
| `fCombatRangedBowAttackHoldTimeAbsoluteMin` | Combat des PNJ, à distance, flèches, attaque : durée à ne pas dépasser minimum de maintien | 0.1 | `Project76Profile.exe+8002340` |  |
| `fCombatRangedBowAttackHoldTimeMax` | Combat des PNJ, à distance, flèches, attaque : durée maximum de maintien | 1.5 | `Project76Profile.exe+8002320` |  |
| `fCombatRangedBowAttackHoldTimeMin` | Combat des PNJ, à distance, flèches, attaque : durée minimum de maintien | 0.25 | `Project76Profile.exe+8002300` |  |
| `fCombatRangedBowAttackHoldTimeMinDistance` | Combat des PNJ, à distance, flèches, attaque, maintien : distance minimum de durée | 256 | `Project76Profile.exe+8002360` |  |
| [[fCombatRangedBowAttackMaximumHoldTime]] | Combat des PNJ, à distance, flèches, attaque : durée maximum de maintien | 10 | `Project76Profile.exe+8002380` |  |
| `fCombatRangedBowProjectileFiringArc` | Combat des PNJ, à distance, flèches, projectiles : arc de tir | 30 | `Project76Profile.exe+80023A0` |  |
| `fCombatRangedGrenadeExplosionRadiusPower` | Combat des PNJ, à distance, grenades, énergie : rayon des explosions | 0.25 | `Project76Profile.exe+80025A0` |  |
| [[fCombatRangedGrenadeFlushTargetDelay]] | Combat des PNJ, à distance, grenades, vidage : délai de la cible | 15 | `Project76Profile.exe+8002720` |  |
| `fCombatRangedGrenadeFlushTargetGroupDelay` | Combat des PNJ, à distance, grenades, vidage, cible : délai du groupe | 5 | `Project76Profile.exe+8002740` |  |
| [[fCombatRangedGrenadeFlushTargetLastSeenTime]] | Combat des PNJ, à distance, grenades, vidage : durée la dernière fois déjà vue de la cible | 5 | `Project76Profile.exe+8002700` |  |
| [[fCombatRangedGrenadeProjectileDelay]] | Combat des PNJ, à distance, grenades : délai des projectiles | 0.5 | `Project76Profile.exe+8002580` |  |
| `fCombatRangedGrenadeProjectileFiringArc` | Combat des PNJ, à distance, grenades, projectiles : arc de tir | 30 | `Project76Profile.exe+8002560` |  |
| `fCombatRangedGrenadeSuppressChance` | Combat des PNJ, à distance, grenades : chance de tir de couverture | 0.75 | `Project76Profile.exe+8002840` |  |
| [[fCombatRangedGrenadeSuppressChanceSelf]] | Combat des PNJ, à distance, grenades, soi-même : chance de tir de couverture | 0.5 | `Project76Profile.exe+8002860` |  |
| `fCombatRangedGrenadeSuppressScoreMult` | Combat des PNJ, à distance, grenades, tir de couverture : multiplicateur de note | 0.25 | `Project76Profile.exe+8002880` |  |
| [[fCombatRangedGrenadeThrowAtGroupMinExplosionRadius]] | Combat des PNJ, à distance, grenades, lancer sur le groupe : rayon minimum des explosions | 192 | `Project76Profile.exe+8002820` |  |
| `fCombatRangedGrenadeThrowChanceMax` | Combat des PNJ, à distance, grenades : chance maximum de lancer | 0.05 | `Project76Profile.exe+80025E0` |  |
| `fCombatRangedGrenadeThrowChanceMin` | Combat des PNJ, à distance, grenades : chance minimum de lancer | 0 | `Project76Profile.exe+80025C0` |  |
| `fCombatRangedGrenadeThrowChanceMultCover` | Combat des PNJ, à distance, grenades, lancer, à couvert : multiplicateur de chance | 0.5 | `Project76Profile.exe+80026A0` |  |
| `fCombatRangedGrenadeThrowChanceMultInitial` | Combat des PNJ, à distance, grenades, lancer : multiplicateur de chance au départ | 2 | `Project76Profile.exe+8002640` |  |
| [[fCombatRangedGrenadeThrowChanceMultLimited]] | Combat des PNJ, à distance, grenades, lancer, chance, multiplicateur : limite | 0.25 | `Project76Profile.exe+80026E0` |  |
| `fCombatRangedGrenadeThrowChanceMultMax` | Combat des PNJ, à distance, grenades, lancer : multiplicateur de chance maximum | 10 | `Project76Profile.exe+8002620` |  |
| `fCombatRangedGrenadeThrowChanceMultMin` | Combat des PNJ, à distance, grenades, lancer : multiplicateur de chance minimum | 1 | `Project76Profile.exe+8002600` |  |
| `fCombatRangedGrenadeThrowChanceMultSuppressing` | Combat des PNJ, à distance, grenades, lancer, tir de couverture : multiplicateur de chance | 10 | `Project76Profile.exe+80026C0` |  |
| `fCombatRangedGrenadeThrowChanceMultTimeMax` | Combat des PNJ, à distance, grenades, lancer, chance, multiplicateur : durée maximum | 30 | `Project76Profile.exe+8002680` |  |
| `fCombatRangedGrenadeThrowChanceMultTimeMin` | Combat des PNJ, à distance, grenades, lancer, chance, multiplicateur : durée minimum | 7.5 | `Project76Profile.exe+8002660` |  |
| [[fCombatRangedGrenadeThrowDelay]] | Combat des PNJ, à distance, grenades : délai de lancer | 7.5 | `Project76Profile.exe+8002760` |  |
| `fCombatRangedGrenadeThrowGroupDelay` | Combat des PNJ, à distance, grenades, lancer : délai du groupe | 5 | `Project76Profile.exe+8002780` |  |
| [[fCombatRangedGrenadeThrowMinimumRange]] | Combat des PNJ, à distance, grenades : portée minimum de lancer | 512 | `Project76Profile.exe+80027C0` |  |
| `fCombatRangedGrenadeThrowUnreachableDelay` | Combat des PNJ, à distance, grenades, lancer : délai hors d'atteinte | 2.5 | `Project76Profile.exe+80027A0` |  |
| [[fCombatRangedGunAccuracyExplosionRadiusMult]] | Combat des PNJ, arme à feu, précision, explosions : multiplicateur de rayon | 0.5 | `Project76Profile.exe+8002180` |  |
| [[fCombatRangedGunAccuracyMinAccuracy]] | Combat des PNJ, arme à feu : précision minimum | 0.4 | `Project76Profile.exe+8002160` |  |
| [[fCombatRangedGunAccuracyMinFireConeSize]] | Combat des PNJ, arme à feu, précision, tir : taille minimum de cône | 0.1 | `Project76Profile.exe+8002220` |  |
| `fCombatRangedGunAccuracyMinRange` | Combat des PNJ, arme à feu : portée minimum de précision | 512 | `Project76Profile.exe+8002140` |  |
| `fCombatRangedGunAccuracyMultipleProjectileMult` | Combat des PNJ, arme à feu, précision : multiplicateur des projectiles groupés | 1.33 | `Project76Profile.exe+8002240` |  |
| `fCombatRangedGunAccuracyRoFCapacityThreshold` | Combat des PNJ, arme à feu, précision, lecture seule : seuil de limite (F) | 100 | `Project76Profile.exe+80021E0` |  |
| `fCombatRangedGunAccuracyRoFMult` | Combat des PNJ, arme à feu, précision : multiplicateur de lecture seule (F) | 3 | `Project76Profile.exe+8002200` |  |
