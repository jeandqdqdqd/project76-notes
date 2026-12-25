---
type: "liste"
---
# Réglages - Armure et dégâts 01

Retour : [[Réglages - Armure et dégâts]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `bAimModelCrippledLimbsAffectPlayer` | Visée de l'arme, membres blessés, « Affect ». Option : le joueur (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8036360` |  |
| `bArmorConditionDamage` | Armure. Option : dégâts d'état (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8010BF0` | Peut-être |
| `bEnablePowerArmorHUD` | Armure assistée. Active : l'affichage en jeu (1 = oui, 0 = non) | 1 | `Project76Profile.exe+8042F50` |  |
| `bEssentialTakeNoDamage:GamePlay` | Jeu. Option : ramassage indispensable sans dégâts (1 = oui, 0 = non) | 1 | `Project76Profile.exe+805DA88` | Peut-être |
| `bFallDamageEnabled` | Active : les dégâts de chute (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80176D0` |  |
| `bHealthBarShowing:GamePlay` | Jeu, vie, jauge. Option : affichage (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805DA68` |  |
| `bHealthRegenFromRacePlayerOnly:General` | Général, vie, joueur, uniquement. Option : récupération depuis la race (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FFF218` |  |
| `bShowDamageNumbers:Adventure` | Adventure. Affiche : nombre de dégâts (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8042E50` |  |
| `bShowDamageNumbers:Survival` | Survival. Affiche : nombre de dégâts (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8042E70` |  |
| `bUseNormalizedDamageResistFormula` | Résistance, « Formula ». Utilise : dégâts de mise à l'échelle (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8014450` |  |
| [[fActionPointsBlockDmgMult]] | Points d'action (PA), parade : multiplicateur de dégâts | 0 | `Project76Profile.exe+80131D0` |  |
| [[fActionPointsPowerAttackMult]] | Points d'action (PA) : multiplicateur d'attaque puissante | 1.5 | `Project76Profile.exe+802C688` |  |
| [[fActionPointsPowerBashBase]] | Points d'action (PA), énergie : coup de crosse de base | 10 | `Project76Profile.exe+8013250` |  |
| `fActorArmorDesirabilityDamageMult` | Personnages, armure, intérêt d'un choix : multiplicateur de dégâts | 0.5 | `Project76Profile.exe+8017630` | Peut-être |
| `fActorArmorDesirabilitySkillMult` | Personnages, armure, intérêt d'un choix : multiplicateur des compétences | 10 | `Project76Profile.exe+8017650` | Peut-être |
| `fActorSwimBreathDamage` | Personnages : dégâts de la respiration | 0.08 | `Project76Profile.exe+8017C30` | Peut-être |
| `fAIFleeHealthMult` | PNJ, fuite : multiplicateur de la vie | 20 | `Project76Profile.exe+800ED10` | Peut-être |
| `fAimCrippleWobbleHipMult` | Visée, membres blessés, balancement : multiplicateur sans viser | 1 | `Project76Profile.exe+8014EF0` |  |
| `fAimCrippleWobbleMultipleLimbs` | Visée, membres blessés, balancement : les membres groupés | 1 | `Project76Profile.exe+8014ED0` |  |
| `fAimCrippleWobbleSingleLimb` | Visée, membres blessés, balancement : les membres seuls | 0.5 | `Project76Profile.exe+8014EB0` |  |
| `fAIMeleeArmorMult` | PNJ, au corps à corps : multiplicateur d'armure | 1 | `Project76Profile.exe+800EC70` | Peut-être |
| [[fAimStabilityCrippledArmPenalty]] | Visée, stabilité, membres blessés : pénalité des membres | -0.2 | `Project76Profile.exe+8014E50` |  |
| `fAIPowerAttackCreatureChance` | PNJ, attaque puissante : chance des créatures | 75 | `Project76Profile.exe+8010010` | Peut-être |
| `fAIPowerAttackKnockdownBonus` | PNJ, attaque puissante : bonus de déséquilibre | 15 | `Project76Profile.exe+8010070` | Peut-être |
| `fAIPowerAttackNPCChance` | PNJ, attaque puissante : chance des PNJ | 20 | `Project76Profile.exe+8010030` | Peut-être |
| [[fAnimateDelayHealthBarInitialDelay]] | Vie, jauge : délai au départ des animations | 0.5 | `Project76Profile.exe+7FFD928` |  |
| [[fAnimateDelayHealthBarSpeed]] | Animations, délai, vie : vitesse de la jauge | 2 | `Project76Profile.exe+7FFD948` |  |
| `fAPRestoredOnPowerArmorExit` | Sortie : récupération des points d'action (PA) sur l'armure assistée | 30 | `Project76Profile.exe+8019DF0` | Peut-être |
| `fArmorBaseFactor` | Armure : coefficient de base | 0 | `Project76Profile.exe+8014950` | Peut-être |
| [[fArmorRatingBase]] | Armure : niveau de qualité de base | 1 | `Project76Profile.exe+8014990` |  |
| [[fArmorRatingMax]] | Armure : niveau de qualité maximum | 2.5 | `Project76Profile.exe+8014970` |  |
| [[fArmorRatingPCBase]] | Armure, PC : niveau de qualité de base | 1 | `Project76Profile.exe+80149D0` |  |
| [[fArmorRatingPCMax]] | Armure, PC : niveau de qualité maximum | 1.4 | `Project76Profile.exe+80149B0` |  |
| `fArmorWeightLightMaxMod` | Armure, poids : correction maximum de la lumière | 0.6 | `Project76Profile.exe+80175B0` | Peut-être |
| `fAudioRumblePowerAttackAdj:audio` | Audio, son, vibration de manette, attaque puissante : « Adj » | -0.15 | `Project76Profile.exe+805A020` |  |
| [[fAVDHealthStartEndMult]] | Statistiques calculées, vie, début : multiplicateur de fin | 5 | `Project76Profile.exe+7FFF3B8` |  |
| [[fAVDMeleeDamageMult]] | Statistiques calculées, au corps à corps : multiplicateur de dégâts | 0.05 | `Project76Profile.exe+7FFF058` |  |
| `fAVDUnarmedDamageMult` | Statistiques calculées, au corps à corps : multiplicateur de dégâts | 0 | `Project76Profile.exe+7FFF038` |  |
| `fBlockPowerAttackMult` | Parade : multiplicateur d'attaque puissante | 1 | `Project76Profile.exe+8014AB0` |  |
| [[fBloodSplatterCountDamageBase]] | Sang sur l'écran : dégâts de base de nombre | 0 | `Project76Profile.exe+8012190` |  |
| [[fBloodSplatterCountDamageMult]] | Sang sur l'écran, nombre : multiplicateur de dégâts | 0.1 | `Project76Profile.exe+80121B0` |  |
| `fClothingArmorBase` | Tissus : armure de base | 0 | `Project76Profile.exe+8017050` |  |
| `fClothingArmorScale` | Tissus : échelle d'armure | 1 | `Project76Profile.exe+8017030` |  |
| `fDamageArmConditionBase` | Dégâts : état de base des membres | 0.2 | `Project76Profile.exe+8012710` | Peut-être |
| `fDamageArmConditionMult` | Dégâts, membres : multiplicateur d'état | 0.8 | `Project76Profile.exe+80126F0` | Peut-être |
| [[fDamagedHealthRegenDelay]] | Dégâts, vie : délai de récupération | 0.5 | `Project76Profile.exe+80189D0` |  |
| `fDamageNumberMaxDistance` | Dégâts : distance maximum de nombre | 8000 | `Project76Profile.exe+80239E0` | Peut-être |
| [[fDamagePCSkillMax]] | PC, compétences : dégâts maximum | 1.5 | `Project76Profile.exe+80125B0` |  |
| [[fDamagePCSkillMin]] | PC, compétences : dégâts minimum | 1 | `Project76Profile.exe+8012590` |  |
| [[fDamageSkillMax]] | Compétences : dégâts maximum | 3 | `Project76Profile.exe+8012570` |  |
| [[fDamageSkillMin]] | Compétences : dégâts minimum | 1 | `Project76Profile.exe+8012550` |  |
| [[fDamageStrengthBase]] | Force de base de dégâts | 1 | `Project76Profile.exe+8012650` |  |
| `fDamageStrengthMult` | Dégâts : multiplicateur de force | 0.1 | `Project76Profile.exe+8012670` |  |
| `fDamageToArmorPercentage` | Dégâts avant armure, en pourcentage | 0.35 | `Project76Profile.exe+8012690` | Peut-être |
| `fDamageUnarmedPenalty` | Dégâts : pénalité au corps à corps | 0.2 | `Project76Profile.exe+80126D0` |  |
| `fDeathForceDamageMax` | Mort : dégâts maximum de force | 40 | `Project76Profile.exe+8012CF0` |  |
| `fDeathForceDamageMin` | Mort : dégâts minimum de force | 1 | `Project76Profile.exe+8012CD0` |  |
| `fDeathForceRangedDamageMax` | Mort, force : dégâts maximum à distance | 50 | `Project76Profile.exe+8012D70` |  |
| `fDeathForceRangedDamageMin` | Mort, force : dégâts minimum à distance | 1 | `Project76Profile.exe+8012D50` |  |
| `fDefaultHealth` | La vie par défaut | 0 | `Project76Profile.exe+7FF7BB0` |  |
| `fDestructionMassHealthMult` | Objets destructibles, masse : multiplicateur de la vie | 0.5 | `Project76Profile.exe+7FD3698` |  |
| `fDirectionalFogPower` | Brouillard, énergie : direction | 8 | `Project76Profile.exe+7FFB908` |  |
| `fEnemyHealthBarTimer` | Ennemis, vie : minuteur de la jauge | 5.5 | `Project76Profile.exe+80116D0` | Peut-être |
| `fEnergyArmorBase` | Énergie : armure de base | 0 | `Project76Profile.exe+8014130` |  |
| `fEnergyArmorBase_NORM` | Énergie : armure de base normal | 51 | `Project76Profile.exe+8014670` |  |
| `fEnergyArmorDmgReductionExp` | Énergie, armure, dégâts : expérience de baisse | 0.365 | `Project76Profile.exe+8014150` |  |
| `fEnergyArmorDmgReductionExp_NORM` | Énergie, armure, dégâts : expérience normale de baisse | 0.6377 | `Project76Profile.exe+8014690` |  |
| `fEnergyArmorFactor` | Énergie : coefficient d'armure | 1 | `Project76Profile.exe+8014110` |  |
| `fEnergyArmorFactor_NORM` | Énergie : coefficient normal d'armure | 1 | `Project76Profile.exe+8014650` |  |
| `fEnergyDamageBase` | Dégâts de base de l'énergie | 0 | `Project76Profile.exe+80140F0` |  |
| `fEnergyDamageFactor` | Énergie : coefficient de dégâts | 0.15 | `Project76Profile.exe+80140D0` |  |
| `fEnergyMaxDamageReduction` | Énergie : baisse maximum de dégâts | 0.99 | `Project76Profile.exe+8014170` |  |
| `fEnergyMaxDamageReduction_NORM` | Énergie : baisse maximum normale de dégâts | 0.8 | `Project76Profile.exe+80146B0` |  |
| `fEnergyMinDamageReduction` | Énergie : baisse minimum de dégâts | 0.01 | `Project76Profile.exe+8014190` |  |
| `fEnergyMinDamageReduction_NORM` | Énergie : baisse minimum normale de dégâts | 0.01 | `Project76Profile.exe+80146D0` |  |
| `fEssentialHealthPercentReGain` | Vie indispensable : hausse de « Re », en pourcentage | 0.3 | `Project76Profile.exe+8018F70` | Peut-être |
| [[fEssentialNPCMinimumHealth]] | PNJ indispensable : la vie minimum | -30 | `Project76Profile.exe+7FFEB68` |  |
| `fExplodeLimbRemovalDelay` | Explosions, membres : délai de suppression | 0.03 | `Project76Profile.exe+8011F50` | Peut-être |
| `fFallLegDamageMult` | Chute, membres : multiplicateur de dégâts | 0.5 | `Project76Profile.exe+8017AD0` |  |
| `fFireArmorBase` | Tir : armure de base | 0 | `Project76Profile.exe+8013F70` |  |
| `fFireArmorBase_NORM` | Tir : armure de base normal | 51 | `Project76Profile.exe+8014530` |  |
| `fFireArmorDmgReductionExp` | Tir, armure, dégâts : expérience de baisse | 0.365 | `Project76Profile.exe+8013F90` |  |
| `fFireArmorDmgReductionExp_NORM` | Tir, armure, dégâts : expérience normale de baisse | 0.6377 | `Project76Profile.exe+8014550` |  |
| `fFireArmorFactor` | Tir : coefficient d'armure | 1 | `Project76Profile.exe+8013F50` |  |
| `fFireArmorFactor_NORM` | Tir : coefficient normal d'armure | 1 | `Project76Profile.exe+8014510` |  |
| `fFireDamageBase` | Dégâts de base de tir | 0 | `Project76Profile.exe+8013F30` |  |
| `fFireDamageFactor` | Tir : coefficient de dégâts | 0.15 | `Project76Profile.exe+8013F10` |  |
| `fFireMaxDamageReduction` | Tir : baisse maximum de dégâts | 0.99 | `Project76Profile.exe+8013FB0` |  |
| `fFireMaxDamageReduction_NORM` | Tir : baisse maximum normale de dégâts | 0.8 | `Project76Profile.exe+8014570` |  |
| `fFireMinDamageReduction` | Tir : baisse minimum de dégâts | 0.01 | `Project76Profile.exe+8013FD0` |  |
| `fFireMinDamageReduction_NORM` | Tir : baisse minimum normale de dégâts | 0.01 | `Project76Profile.exe+8014590` |  |
| `fFoodHealthDegradationRatePerMinute` | Nourriture et la boisson, vie : rythme d'atténuation, en minutes | 1 | `Project76Profile.exe+801AC10` | Peut-être |
| `fFOWDeathForceDefaultDamage` | Mondes personnalisés, mort : dégâts par défaut de force | 20 | `Project76Profile.exe+8012E70` |  |
| `fFrostArmorBase` | Froid : armure de base | 0 | `Project76Profile.exe+8014050` |  |
| `fFrostArmorBase_NORM` | Froid : armure de base normal | 51 | `Project76Profile.exe+80145D0` |  |
| `fFrostArmorDmgReductionExp` | Froid, armure, dégâts : expérience de baisse | 0.365 | `Project76Profile.exe+8014070` |  |
| `fFrostArmorDmgReductionExp_NORM` | Froid, armure, dégâts : expérience normale de baisse | 0.6377 | `Project76Profile.exe+80145F0` |  |
| `fFrostArmorFactor` | Froid : coefficient d'armure | 1 | `Project76Profile.exe+8014030` |  |
| `fFrostArmorFactor_NORM` | Froid : coefficient normal d'armure | 1 | `Project76Profile.exe+80145B0` |  |
| `fFrostDamageBase` | Dégâts de base du froid | 0 | `Project76Profile.exe+8014010` |  |
| `fFrostDamageFactor` | Froid : coefficient de dégâts | 0.15 | `Project76Profile.exe+8013FF0` |  |
| `fFrostMaxDamageReduction` | Froid : baisse maximum de dégâts | 0.99 | `Project76Profile.exe+8014090` |  |
| `fFrostMaxDamageReduction_NORM` | Froid : baisse maximum normale de dégâts | 0.8 | `Project76Profile.exe+8014610` |  |
| `fFrostMinDamageReduction` | Froid : baisse minimum de dégâts | 0.01 | `Project76Profile.exe+80140B0` |  |
| `fFrostMinDamageReduction_NORM` | Froid : baisse minimum normale de dégâts | 0.01 | `Project76Profile.exe+8014630` |  |
| `fHandDamageSkillBase` | Compétences : dégâts de base des mains | 0 | `Project76Profile.exe+8010A50` | Peut-être |
| `fHandDamageSkillMult` | Mains, dégâts : multiplicateur des compétences | 1 | `Project76Profile.exe+8010A70` | Peut-être |
| `fHandDamageStrengthBase` | Mains : force de base de dégâts | 0 | `Project76Profile.exe+8010A90` | Peut-être |
| `fHandDamageStrengthMult` | Mains, dégâts : multiplicateur de force | 0 | `Project76Profile.exe+8010AB0` | Peut-être |
| `fHandHealthMax` | Mains : la vie maximum | 20 | `Project76Profile.exe+8010AF0` | Peut-être |
| `fHandHealthMin` | Mains : la vie minimum | 1 | `Project76Profile.exe+8010AD0` | Peut-être |
| `fHealthDataValue1` | Vie : valeur des données (n° 1) | 1.1 | `Project76Profile.exe+7FD3398` | Peut-être |
| `fHealthDataValue2` | Vie : valeur des données (n° 2) | 1.2 | `Project76Profile.exe+7FD33F8` | Peut-être |
| `fHealthDataValue3` | Vie : valeur des données (n° 3) | 1.3 | `Project76Profile.exe+7FD3458` | Peut-être |
| `fHealthDataValue4` | Vie : valeur des données (n° 4) | 1.4 | `Project76Profile.exe+7FD34B8` | Peut-être |
| `fHealthDataValue5` | Vie : valeur des données (n° 5) | 1.5 | `Project76Profile.exe+7FD3518` | Peut-être |
| `fHealthDataValue6` | Vie : valeur des données (n° 6) | 1.6 | `Project76Profile.exe+7FD3578` | Peut-être |
| [[fHealthEnduranceMult]] | Vie : multiplicateur de la fatigue | 0 | `Project76Profile.exe+7FFF3D8` |  |
| [[fHealthEnduranceOffset]] | Vie : décalage de la fatigue | 0 | `Project76Profile.exe+7FFF3F8` |  |
| [[fHealthRegenDelayMax]] | Vie : délai maximum de récupération | 5 | `Project76Profile.exe+7FFF0B8` |  |
| `fInitialPowerAttackDelay` | Délai au départ d'attaque puissante | 0.3 | `Project76Profile.exe+805FCA0` | Peut-être |
| `fInitialPowerBashDelay` | Énergie : délai au départ de coup de crosse | 0.3 | `Project76Profile.exe+805FCE0` | Peut-être |
| [[fKnockbackDamageBase]] | Dégâts de base de déséquilibre | 0 | `Project76Profile.exe+8012990` |  |
| [[fKnockbackDamageMult]] | Déséquilibre : multiplicateur de dégâts | 5 | `Project76Profile.exe+80129B0` |  |
| [[fKnockdownBaseHealthThreshold]] | Déséquilibre : seuil de base de la vie | 75 | `Project76Profile.exe+8012F50` |  |
| [[fKnockdownCurrentHealthThreshold]] | Déséquilibre : seuil en cours de la vie | 50 | `Project76Profile.exe+8012F70` |  |
| [[fKnockdownDamageBase]] | Dégâts de base de déséquilibre | 0 | `Project76Profile.exe+80128F0` |  |
| [[fKnockdownDamageMult]] | Déséquilibre : multiplicateur de dégâts | 0.3 | `Project76Profile.exe+8012910` |  |
| [[fLimbArmorBase]] | Membres : armure de base | 0 | `Project76Profile.exe+8014FB0` |  |
| [[fLimbArmorDmgReductionExp]] | Membres, armure, dégâts : expérience de baisse | 0.365 | `Project76Profile.exe+8014FD0` |  |
| [[fLimbArmorFactor]] | Membres : coefficient d'armure | 1 | `Project76Profile.exe+8014F90` |  |
| [[fLimbDamageBase]] | Les membres blessés de base | 0 | `Project76Profile.exe+8014F70` |  |
| [[fLimbDamageFactor]] | Coefficient des membres blessés | 0.15 | `Project76Profile.exe+8014F50` |  |
| [[fLimbMaxDamageReduction]] | Membres : baisse maximum de dégâts | 0.99 | `Project76Profile.exe+8015010` |  |
| [[fLimbMinDamageReduction]] | Membres : baisse minimum de dégâts | 0.01 | `Project76Profile.exe+8014FF0` |  |
| `fLowLevelNPCBaseHealthMult` | Niveau bas, PNJ : multiplicateur de base de la vie | 0.25 | `Project76Profile.exe+8017070` | Peut-être |
| `fMagicLesserPowerCooldownTimer` | Effets magiques, énergie faible : minuteur de temps de repos | 3 | `Project76Profile.exe+801E098` |  |
| `fMagicResistActorSkillBase` | Effets magiques, résistance, personnages : les compétences de base | 0 | `Project76Profile.exe+801D1F8` | Peut-être |
| `fMagicResistActorSkillMult` | Effets magiques, résistance, personnages : multiplicateur des compétences | -0.0025 | `Project76Profile.exe+801D218` | Peut-être |
| `fMagicResistTargetWillpowerBase` | Effets magiques, résistance, cible : la volonté de base | 0 | `Project76Profile.exe+801D238` | Peut-être |
| `fMagicResistTargetWillpowerMult` | Effets magiques, résistance, cible : multiplicateur de la volonté | 0.005 | `Project76Profile.exe+801D258` | Peut-être |
| [[fMagicWardPowerMaxBase]] | Effets magiques, protection : énergie maximum de base | 1.3 | `Project76Profile.exe+801E118` |  |
| [[fMagicWardPowerMaxMult]] | Effets magiques, protection : multiplicateur maximum d'énergie | 0 | `Project76Profile.exe+801E138` |  |
| `fMaximumTransitionTime_ARMOR_STATE_ENTERING` | Transition, durée, entrée : état maximum d'armure | 10 | `Project76Profile.exe+8037478` |  |
| `fMaximumTransitionTime_ARMOR_STATE_ENTERING_COMPLETE` | Transition, durée, entrée, fin : état maximum d'armure | 30 | `Project76Profile.exe+8037498` |  |
| `fMaximumTransitionTime_ARMOR_STATE_ENTERING_INITIALIZE` | Transition, durée, entrée, préparation : état maximum d'armure | 30 | `Project76Profile.exe+8037458` |  |
| `fMaximumTransitionTime_ARMOR_STATE_EXIT_AWAITING_PRELOAD` | Transition, durée, sortie, « AWAITING », chargement : état maximum d'armure | 10 | `Project76Profile.exe+8037518` |  |
| `fMaximumTransitionTime_ARMOR_STATE_EXIT_INITIALIZE` | Transition, durée, sortie, préparation : état maximum d'armure | 10 | `Project76Profile.exe+80374D8` |  |
| `fMaximumTransitionTime_ARMOR_STATE_EXIT_LOADING_ACTOR` | Transition, durée, sortie, chargement, personnages : état maximum d'armure | 10 | `Project76Profile.exe+8037538` |  |
| `fMaximumTransitionTime_ARMOR_STATE_EXIT_LOADING_FURNITURE` | Transition, durée, sortie, chargement, meubles : état maximum d'armure | 10 | `Project76Profile.exe+80374F8` |  |
| `fMaximumTransitionTime_ARMOR_STATE_EXITING` | Transition, durée, sortie : état maximum d'armure | 10 | `Project76Profile.exe+8037558` |  |
| `fMaximumTransitionTime_ARMOR_STATE_IN` | Transition, durée : état maximum d'armure | 10 | `Project76Profile.exe+80374B8` |  |
| `fMaximumTransitionTime_ARMOR_STATE_NONE` | Transition, durée : état maximum d'armure | 30 | `Project76Profile.exe+8037438` |  |
| `fNPCAttributeHealthMult` | PNJ, statistiques : multiplicateur de la vie | 0.5 | `Project76Profile.exe+80170D0` | Peut-être |
| `fPCBaseHealthMult` | PC : multiplicateur de base de la vie | 2 | `Project76Profile.exe+8017F10` | Peut-être |
| `fPerkHeavyArmorExpertSpeedMult` | Atouts, armure lourde, difficulté : multiplicateur de vitesse | 0.5 | `Project76Profile.exe+8017950` | Peut-être |
| `fPerkHeavyArmorJourneymanDamageMult` | Atouts, armure lourde : multiplicateur de dégâts moyens | 0.5 | `Project76Profile.exe+80179F0` | Peut-être |
| `fPerkHeavyArmorMasterSpeedMult` | Atouts, armure lourde, difficulté : multiplicateur de vitesse | 0 | `Project76Profile.exe+8017970` | Peut-être |
| `fPerkHeavyArmorNoviceDamageMult` | Atouts, armure lourde, difficulté : multiplicateur de dégâts | 1.5 | `Project76Profile.exe+80179D0` | Peut-être |
| `fPerkHeavyArmorSinkGravityMult` | Atouts, armure lourde, « Sink » : multiplicateur de la trajectoire | 15 | `Project76Profile.exe+8017930` | Peut-être |
| `fPerkLightArmorExpertSpeedMult` | Atouts, armure légère, difficulté : multiplicateur de vitesse | 0 | `Project76Profile.exe+8017990` | Peut-être |
| `fPerkLightArmorJourneymanDamageMult` | Atouts, armure légère : multiplicateur de dégâts moyens | 0.5 | `Project76Profile.exe+8017A10` | Peut-être |
| `fPerkLightArmorMasterRatingMult` | Atouts, armure légère, difficulté : multiplicateur de niveau de qualité | 1.5 | `Project76Profile.exe+8011A10` | Peut-être |
| `fPerkLightArmorNoviceDamageMult` | Atouts, armure légère, difficulté : multiplicateur de dégâts | 1.5 | `Project76Profile.exe+80179B0` | Peut-être |
| `fPhysicalArmorBase` | Physique : armure de base | 0 | `Project76Profile.exe+8013E90` |  |
| `fPhysicalArmorBase_NORM` | Physique : armure de base normal | 51 | `Project76Profile.exe+8014490` |  |
| `fPhysicalArmorDmgReductionExp` | Physique, armure, dégâts : expérience de baisse | 0.365 | `Project76Profile.exe+8013EB0` |  |
| `fPhysicalArmorDmgReductionExp_NORM` | Physique, armure, dégâts : expérience normale de baisse | 0.6377 | `Project76Profile.exe+80144B0` |  |
| `fPhysicalArmorFactor` | Physique : coefficient d'armure | 1 | `Project76Profile.exe+8013E70` |  |
| `fPhysicalArmorFactor_NORM` | Physique : coefficient normal d'armure | 1 | `Project76Profile.exe+8014470` |  |
| `fPhysicalDamageBase` | Dégâts de base de la physique | 0 | `Project76Profile.exe+8013E50` |  |
| `fPhysicalDamageFactor` | Physique : coefficient de dégâts | 0.15 | `Project76Profile.exe+8013E30` |  |
| `fPhysicalMaxDamageReduction` | Physique : baisse maximum de dégâts | 0.99 | `Project76Profile.exe+8013ED0` |  |
| `fPhysicalMaxDamageReduction_NORM` | Physique : baisse maximum normale de dégâts | 0.8 | `Project76Profile.exe+80144D0` |  |
| `fPhysicalMinDamageReduction` | Physique : baisse minimum de dégâts | 0.01 | `Project76Profile.exe+8013EF0` |  |
| `fPhysicalMinDamageReduction_NORM` | Physique : baisse minimum normale de dégâts | 0.01 | `Project76Profile.exe+80144F0` |  |
| [[fPhysicsDamage1Damage]] | Physique : dégâts (n° 1) | 1 | `Project76Profile.exe+8011D90` |  |
| `fPhysicsDamage1Mass` | Physique : masse de dégâts (n° 1) | 20 | `Project76Profile.exe+8011D30` |  |
| [[fPhysicsDamage2Damage]] | Physique : dégâts (n° 2) | 5 | `Project76Profile.exe+8011DB0` |  |
| `fPhysicsDamage2Mass` | Physique : masse de dégâts (n° 2) | 50 | `Project76Profile.exe+8011D50` |  |
| [[fPhysicsDamage3Damage]] | Physique : dégâts (n° 3) | 100 | `Project76Profile.exe+8011DD0` |  |
| `fPhysicsDamage3Mass` | Physique : masse de dégâts (n° 3) | 100 | `Project76Profile.exe+8011D70` |  |
| [[fPhysicsDamageSpeedBase]] | Physique : vitesse de base de dégâts | 1 | `Project76Profile.exe+8011DF0` |  |
| [[fPhysicsDamageSpeedMin]] | Physique : vitesse minimum de dégâts | 500 | `Project76Profile.exe+8011E30` |  |
| [[fPhysicsDamageSpeedMult]] | Physique, dégâts : multiplicateur de vitesse | 0.0001 | `Project76Profile.exe+8011E10` |  |
| `fPlayerBaseReviveHealth` | Joueur, réanimation : la vie de base | 1 | `Project76Profile.exe+80257A0` | Peut-être |
| [[fPlayerHealthHeartbeatFast]] | Joueur : rythme rapide de la vie | 0.1 | `Project76Profile.exe+8017110` |  |
| [[fPlayerHealthHeartbeatSlow]] | Joueur : rythme lent de la vie | 0.2 | `Project76Profile.exe+80170F0` |  |
| `fPlayerHealthSaveOnPauseLimit:GamePlay` | Jeu, joueur, vie : limite des sauvegardes sur pause | 0.25 | `Project76Profile.exe+805DD08` |  |
| `fPlayerLowHealthSnapshotFadeInTime` | Joueur, vie basse, états envoyés par le réseau : durée d'apparition progressive | 0.5 | `Project76Profile.exe+8018910` |  |
| [[fPlayerLowHealthSnapshotFadeOutTime]] | Joueur, vie basse, états envoyés par le réseau : durée de disparition progressive | 8 | `Project76Profile.exe+8018950` |  |
| `fPlayerMaxBlockResistance` | Joueur, parade : la résistance maximum | 100 | `Project76Profile.exe+8019010` |  |
| `fPlayerMobilityBothLegsCrippledSpeedMult` | Joueur, déplacement, deux, « Legs », membres blessés : multiplicateur de vitesse | 0.4 | `Project76Profile.exe+7FFDA48` |  |
| `fPlayerMobilityOneLegCrippledSpeedMult` | Joueur, déplacement, membres seuls, membres blessés : multiplicateur de vitesse | 0.5 | `Project76Profile.exe+7FFDA28` |  |
| `fPoisonArmorBase` | Poison : armure de base | 0 | `Project76Profile.exe+80143D0` |  |
| `fPoisonArmorBase_NORM` | Poison : armure de base normal | 51 | `Project76Profile.exe+8014850` |  |
| `fPoisonArmorDmgReductionExp` | Poison, armure, dégâts : expérience de baisse | 0.365 | `Project76Profile.exe+80143F0` |  |
| `fPoisonArmorDmgReductionExp_NORM` | Poison, armure, dégâts : expérience normale de baisse | 0.6377 | `Project76Profile.exe+8014870` |  |
| `fPoisonArmorFactor` | Poison : coefficient d'armure | 1 | `Project76Profile.exe+80143B0` |  |
| `fPoisonArmorFactor_NORM` | Poison : coefficient normal d'armure | 1 | `Project76Profile.exe+8014830` |  |
