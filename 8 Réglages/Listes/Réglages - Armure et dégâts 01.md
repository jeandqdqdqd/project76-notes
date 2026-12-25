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
| `bFallDamageEnabled` | Active les dégâts de chute (1 = oui, 0 = non) | 1 | `Project76Profile.exe+80176D0` |  |
| `bHealthBarShowing:GamePlay` | Jeu, vie, jauge. Option : affichage (1 = oui, 0 = non) | 0 | `Project76Profile.exe+805DA68` |  |
| `bHealthRegenFromRacePlayerOnly:General` | Général, vie, joueur, uniquement. Option : récupération depuis la race (1 = oui, 0 = non) | 1 | `Project76Profile.exe+7FFF218` |  |
| `bShowDamageNumbers:Adventure` | Adventure. Affiche : nombre de dégâts (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8042E50` |  |
| `bShowDamageNumbers:Survival` | Survival. Affiche : nombre de dégâts (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8042E70` |  |
| `bUseNormalizedDamageResistFormula` | Choisit le calcul de résistance « normalisé », qui ignore la force du coup (1 = oui, 0 = non) | 0 | `Project76Profile.exe+8014450` |  |
| [[fActionPointsBlockDmgMult]] | Points d'action (PA), parade : multiplicateur de dégâts | 0 | `Project76Profile.exe+80131D0` |  |
| [[fActionPointsPowerAttackMult]] | Multiplie le coût en PA d'une attaque puissante au corps à corps | 1.5 | `Project76Profile.exe+802C688` |  |
| [[fActionPointsPowerBashBase]] | PA de base dépensés par un coup de crosse puissant | 10 | `Project76Profile.exe+8013250` |  |
| `fActorArmorDesirabilityDamageMult` | Personnages, armure, intérêt d'un choix : multiplicateur de dégâts | 0.5 | `Project76Profile.exe+8017630` | Peut-être |
| `fActorArmorDesirabilitySkillMult` | Personnages, armure, intérêt d'un choix : multiplicateur des compétences | 10 | `Project76Profile.exe+8017650` | Peut-être |
| `fActorSwimBreathDamage` | Personnages : dégâts de la respiration | 0.08 | `Project76Profile.exe+8017C30` | Peut-être |
| `fAIFleeHealthMult` | PNJ, fuite : multiplicateur de la vie | 20 | `Project76Profile.exe+800ED10` | Peut-être |
| `fAimCrippleWobbleHipMult` | Visée, membres blessés, balancement : multiplicateur sans viser | 1 | `Project76Profile.exe+8014EF0` |  |
| `fAimCrippleWobbleMultipleLimbs` | Visée, membres blessés, balancement : les membres groupés | 1 | `Project76Profile.exe+8014ED0` |  |
| `fAimCrippleWobbleSingleLimb` | Visée, membres blessés, balancement : les membres seuls | 0.5 | `Project76Profile.exe+8014EB0` |  |
| `fAIMeleeArmorMult` | PNJ, au corps à corps : multiplicateur d'armure | 1 | `Project76Profile.exe+800EC70` | Peut-être |
| [[fAimStabilityCrippledArmPenalty]] | Stabilité de visée ajoutée par bras blessé (négatif = la visée tremble plus) | -0.2 | `Project76Profile.exe+8014E50` |  |
| `fAIPowerAttackCreatureChance` | PNJ, attaque puissante : chance des créatures | 75 | `Project76Profile.exe+8010010` | Peut-être |
| `fAIPowerAttackKnockdownBonus` | PNJ, attaque puissante : bonus de déséquilibre | 15 | `Project76Profile.exe+8010070` | Peut-être |
| `fAIPowerAttackNPCChance` | PNJ, attaque puissante : chance des PNJ | 20 | `Project76Profile.exe+8010030` | Peut-être |
| [[fAnimateDelayHealthBarInitialDelay]] | Vie, jauge : délai au départ des animations | 0.5 | `Project76Profile.exe+7FFD928` |  |
| [[fAnimateDelayHealthBarSpeed]] | Animations, délai, vie : vitesse de la jauge | 2 | `Project76Profile.exe+7FFD948` |  |
| `fAPRestoredOnPowerArmorExit` | Sortie : récupération des points d'action (PA) sur l'armure assistée | 30 | `Project76Profile.exe+8019DF0` | Peut-être |
| `fArmorBaseFactor` | Armure : coefficient de base | 0 | `Project76Profile.exe+8014950` | Peut-être |
| [[fArmorRatingBase]] | PNJ : multiplicateur d'armure avec une compétence de 0 (sert aussi au blocage) | 1 | `Project76Profile.exe+8014990` |  |
| [[fArmorRatingMax]] | PNJ : multiplicateur d'armure avec une compétence de 100 (sert aussi au blocage) | 2.5 | `Project76Profile.exe+8014970` |  |
| [[fArmorRatingPCBase]] | Joueur : multiplicateur d'armure avec une compétence de 0 | 1 | `Project76Profile.exe+80149D0` |  |
| [[fArmorRatingPCMax]] | Joueur : multiplicateur d'armure avec une compétence de 100 | 1.4 | `Project76Profile.exe+80149B0` |  |
| `fArmorWeightLightMaxMod` | Armure, poids : correction maximum de la lumière | 0.6 | `Project76Profile.exe+80175B0` | Peut-être |
| `fAudioRumblePowerAttackAdj:audio` | Audio, son, vibration de manette, attaque puissante : « Adj » | -0.15 | `Project76Profile.exe+805A020` |  |
| [[fAVDHealthStartEndMult]] | Vie ajoutée par point d'Endurance, quel que soit le niveau | 5 | `Project76Profile.exe+7FFF3B8` |  |
| [[fAVDMeleeDamageMult]] | Dégâts de mêlée ajoutés par point de Force (0,05 = +5 %) | 0.05 | `Project76Profile.exe+7FFF058` |  |
| `fAVDUnarmedDamageMult` | Statistiques calculées, au corps à corps : multiplicateur de dégâts | 0 | `Project76Profile.exe+7FFF038` |  |
| `fBlockPowerAttackMult` | Multiplie le blocage contre une attaque puissante | 1 | `Project76Profile.exe+8014AB0` |  |
| [[fBloodSplatterCountDamageBase]] | Taches de sang sur l'écran : nombre fixe ajouté au calcul des dégâts | 0 | `Project76Profile.exe+8012190` |  |
| [[fBloodSplatterCountDamageMult]] | Taches de sang sur l'écran : nombre ajouté selon les dégâts | 0.1 | `Project76Profile.exe+80121B0` |  |
| `fClothingArmorBase` | Tissus : armure de base | 0 | `Project76Profile.exe+8017050` |  |
| `fClothingArmorScale` | Tissus : échelle d'armure | 1 | `Project76Profile.exe+8017030` |  |
| `fDamageArmConditionBase` | Dégâts : état de base des membres | 0.2 | `Project76Profile.exe+8012710` | Peut-être |
| `fDamageArmConditionMult` | Dégâts, membres : multiplicateur d'état | 0.8 | `Project76Profile.exe+80126F0` | Peut-être |
| [[fDamagedHealthRegenDelay]] | Attente avant que la vie remonte après une perte, en secondes | 0.5 | `Project76Profile.exe+80189D0` |  |
| `fDamageNumberMaxDistance` | Dégâts : distance maximum de nombre | 8000 | `Project76Profile.exe+80239E0` | Peut-être |
| [[fDamagePCSkillMax]] | Joueur : multiplicateur de dégâts avec une compétence d'arme de 100 | 1.5 | `Project76Profile.exe+80125B0` |  |
| [[fDamagePCSkillMin]] | Joueur : multiplicateur de dégâts avec une compétence d'arme de 0 | 1 | `Project76Profile.exe+8012590` |  |
| [[fDamageSkillMax]] | PNJ : multiplicateur de dégâts avec une compétence d'arme de 100 | 3 | `Project76Profile.exe+8012570` |  |
| [[fDamageSkillMin]] | PNJ : multiplicateur de dégâts avec une compétence d'arme de 0 | 1 | `Project76Profile.exe+8012550` |  |
| [[fDamageStrengthBase]] | Mains nues : dégâts fixes ajoutés (joueur seulement) | 1 | `Project76Profile.exe+8012650` |  |
| `fDamageStrengthMult` | Mains nues : bonus de dégâts par point de Force (0,1 = +10 %, joueur seulement) | 0.1 | `Project76Profile.exe+8012670` |  |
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
| `fEnergyArmorBase` | Dégâts d'énergie contre la résistance : résistance fixe ajoutée pour tous | 0 | `Project76Profile.exe+8014130` |  |
| `fEnergyArmorBase_NORM` | Dégâts d'énergie, calcul « normalisé » (coupé par défaut) : résistance fixe ajoutée pour tous | 51 | `Project76Profile.exe+8014670` |  |
| `fEnergyArmorDmgReductionExp` | Dégâts d'énergie contre la résistance : puissance du calcul dégâts ÷ résistance | 0.365 | `Project76Profile.exe+8014150` |  |
| `fEnergyArmorDmgReductionExp_NORM` | Dégâts d'énergie, calcul « normalisé » (coupé par défaut) : puissance appliquée à la résistance | 0.6377 | `Project76Profile.exe+8014690` |  |
| `fEnergyArmorFactor` | Dégâts d'énergie contre la résistance : importance de la résistance (plus grand = mieux protégé) | 1 | `Project76Profile.exe+8014110` |  |
| `fEnergyArmorFactor_NORM` | Dégâts d'énergie, calcul « normalisé » (coupé par défaut) : importance de la résistance | 1 | `Project76Profile.exe+8014650` |  |
| `fEnergyDamageBase` | Dégâts d'énergie contre la résistance : valeur fixe ajoutée aux dégâts | 0 | `Project76Profile.exe+80140F0` |  |
| `fEnergyDamageFactor` | Dégâts d'énergie contre la résistance : importance des dégâts (plus grand = la résistance protège moins) | 0.15 | `Project76Profile.exe+80140D0` |  |
| `fEnergyMaxDamageReduction` | Dégâts d'énergie contre la résistance : réduction maximum (0,99 = 99 %) | 0.99 | `Project76Profile.exe+8014170` |  |
| `fEnergyMaxDamageReduction_NORM` | Dégâts d'énergie, calcul « normalisé » (coupé par défaut) : réduction maximum | 0.8 | `Project76Profile.exe+80146B0` |  |
| `fEnergyMinDamageReduction` | Dégâts d'énergie contre la résistance : réduction minimum (0,01 = 1 %) | 0.01 | `Project76Profile.exe+8014190` |  |
| `fEnergyMinDamageReduction_NORM` | Dégâts d'énergie, calcul « normalisé » (coupé par défaut) : réduction minimum | 0.01 | `Project76Profile.exe+80146D0` |  |
| `fEssentialHealthPercentReGain` | Vie indispensable : hausse de « Re », en pourcentage | 0.3 | `Project76Profile.exe+8018F70` | Peut-être |
| [[fEssentialNPCMinimumHealth]] | PNJ indispensable : la vie minimum | -30 | `Project76Profile.exe+7FFEB68` |  |
| `fExplodeLimbRemovalDelay` | Explosions, membres : délai de suppression | 0.03 | `Project76Profile.exe+8011F50` | Peut-être |
| `fFallLegDamageMult` | Chute, membres : multiplicateur de dégâts | 0.5 | `Project76Profile.exe+8017AD0` |  |
| `fFireArmorBase` | Dégâts de feu contre la résistance : résistance fixe ajoutée pour tous | 0 | `Project76Profile.exe+8013F70` |  |
| `fFireArmorBase_NORM` | Dégâts de feu, calcul « normalisé » (coupé par défaut) : résistance fixe ajoutée pour tous | 51 | `Project76Profile.exe+8014530` |  |
| `fFireArmorDmgReductionExp` | Dégâts de feu contre la résistance : puissance du calcul dégâts ÷ résistance | 0.365 | `Project76Profile.exe+8013F90` |  |
| `fFireArmorDmgReductionExp_NORM` | Dégâts de feu, calcul « normalisé » (coupé par défaut) : puissance appliquée à la résistance | 0.6377 | `Project76Profile.exe+8014550` |  |
| `fFireArmorFactor` | Dégâts de feu contre la résistance : importance de la résistance (plus grand = mieux protégé) | 1 | `Project76Profile.exe+8013F50` |  |
| `fFireArmorFactor_NORM` | Dégâts de feu, calcul « normalisé » (coupé par défaut) : importance de la résistance | 1 | `Project76Profile.exe+8014510` |  |
| `fFireDamageBase` | Dégâts de feu contre la résistance : valeur fixe ajoutée aux dégâts | 0 | `Project76Profile.exe+8013F30` |  |
| `fFireDamageFactor` | Dégâts de feu contre la résistance : importance des dégâts (plus grand = la résistance protège moins) | 0.15 | `Project76Profile.exe+8013F10` |  |
| `fFireMaxDamageReduction` | Dégâts de feu contre la résistance : réduction maximum (0,99 = 99 %) | 0.99 | `Project76Profile.exe+8013FB0` |  |
| `fFireMaxDamageReduction_NORM` | Dégâts de feu, calcul « normalisé » (coupé par défaut) : réduction maximum | 0.8 | `Project76Profile.exe+8014570` |  |
| `fFireMinDamageReduction` | Dégâts de feu contre la résistance : réduction minimum (0,01 = 1 %) | 0.01 | `Project76Profile.exe+8013FD0` |  |
| `fFireMinDamageReduction_NORM` | Dégâts de feu, calcul « normalisé » (coupé par défaut) : réduction minimum | 0.01 | `Project76Profile.exe+8014590` |  |
| `fFoodHealthDegradationRatePerMinute` | Nourriture et la boisson, vie : rythme d'atténuation, en minutes | 1 | `Project76Profile.exe+801AC10` | Peut-être |
| `fFOWDeathForceDefaultDamage` | Mondes personnalisés, mort : dégâts par défaut de force | 20 | `Project76Profile.exe+8012E70` |  |
| `fFrostArmorBase` | Dégâts de froid contre la résistance : résistance fixe ajoutée pour tous | 0 | `Project76Profile.exe+8014050` |  |
| `fFrostArmorBase_NORM` | Dégâts de froid, calcul « normalisé » (coupé par défaut) : résistance fixe ajoutée pour tous | 51 | `Project76Profile.exe+80145D0` |  |
| `fFrostArmorDmgReductionExp` | Dégâts de froid contre la résistance : puissance du calcul dégâts ÷ résistance | 0.365 | `Project76Profile.exe+8014070` |  |
| `fFrostArmorDmgReductionExp_NORM` | Dégâts de froid, calcul « normalisé » (coupé par défaut) : puissance appliquée à la résistance | 0.6377 | `Project76Profile.exe+80145F0` |  |
| `fFrostArmorFactor` | Dégâts de froid contre la résistance : importance de la résistance (plus grand = mieux protégé) | 1 | `Project76Profile.exe+8014030` |  |
| `fFrostArmorFactor_NORM` | Dégâts de froid, calcul « normalisé » (coupé par défaut) : importance de la résistance | 1 | `Project76Profile.exe+80145B0` |  |
| `fFrostDamageBase` | Dégâts de froid contre la résistance : valeur fixe ajoutée aux dégâts | 0 | `Project76Profile.exe+8014010` |  |
| `fFrostDamageFactor` | Dégâts de froid contre la résistance : importance des dégâts (plus grand = la résistance protège moins) | 0.15 | `Project76Profile.exe+8013FF0` |  |
| `fFrostMaxDamageReduction` | Dégâts de froid contre la résistance : réduction maximum (0,99 = 99 %) | 0.99 | `Project76Profile.exe+8014090` |  |
| `fFrostMaxDamageReduction_NORM` | Dégâts de froid, calcul « normalisé » (coupé par défaut) : réduction maximum | 0.8 | `Project76Profile.exe+8014610` |  |
| `fFrostMinDamageReduction` | Dégâts de froid contre la résistance : réduction minimum (0,01 = 1 %) | 0.01 | `Project76Profile.exe+80140B0` |  |
| `fFrostMinDamageReduction_NORM` | Dégâts de froid, calcul « normalisé » (coupé par défaut) : réduction minimum | 0.01 | `Project76Profile.exe+8014630` |  |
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
| [[fHealthEnduranceMult]] | Vie gagnée à chaque niveau, par point d'Endurance (à 0, monter de niveau ne donne rien) | 0 | `Project76Profile.exe+7FFF3D8` |  |
| [[fHealthEnduranceOffset]] | Vie fixe gagnée à chaque niveau, sans compter l'Endurance | 0 | `Project76Profile.exe+7FFF3F8` |  |
| [[fHealthRegenDelayMax]] | Vie : délai maximum de récupération | 5 | `Project76Profile.exe+7FFF0B8` |  |
| `fInitialPowerAttackDelay` | Délai au départ d'attaque puissante | 0.3 | `Project76Profile.exe+805FCA0` | Peut-être |
| `fInitialPowerBashDelay` | Énergie : délai au départ de coup de crosse | 0.3 | `Project76Profile.exe+805FCE0` | Peut-être |
| [[fKnockbackDamageBase]] | Recul sur un coup : force fixe | 0 | `Project76Profile.exe+8012990` |  |
| [[fKnockbackDamageMult]] | Recul sur un coup : force ajoutée selon les dégâts | 5 | `Project76Profile.exe+80129B0` |  |
| [[fKnockdownBaseHealthThreshold]] | Chute sur un coup : toujours si les dégâts dépassent ce % de la vie de base | 75 | `Project76Profile.exe+8012F50` |  |
| [[fKnockdownCurrentHealthThreshold]] | Chute sur un coup : jamais si les dégâts ne dépassent pas ce % de la vie restante | 50 | `Project76Profile.exe+8012F70` |  |
| [[fKnockdownDamageBase]] | Chute sur un coup : valeur fixe ajoutée à la chance | 0 | `Project76Profile.exe+80128F0` |  |
| [[fKnockdownDamageMult]] | Chute sur un coup : chance ajoutée selon les dégâts | 0.3 | `Project76Profile.exe+8012910` |  |
| [[fLimbArmorBase]] | Dégâts à un membre : résistance fixe ajoutée pour tous | 0 | `Project76Profile.exe+8014FB0` |  |
| [[fLimbArmorDmgReductionExp]] | Dégâts à un membre : puissance du calcul dégâts ÷ résistance (forme de la réduction) | 0.365 | `Project76Profile.exe+8014FD0` |  |
| [[fLimbArmorFactor]] | Dégâts à un membre : importance de la résistance (plus grand = mieux protégé) | 1 | `Project76Profile.exe+8014F90` |  |
| [[fLimbDamageBase]] | Dégâts à un membre : valeur fixe ajoutée aux dégâts dans la comparaison avec la résistance | 0 | `Project76Profile.exe+8014F70` |  |
| [[fLimbDamageFactor]] | Dégâts à un membre : importance des dégâts face à la résistance (plus grand = la résistance protège moins) | 0.15 | `Project76Profile.exe+8014F50` |  |
| [[fLimbMaxDamageReduction]] | Dégâts à un membre : réduction maximum possible (0,99 = 99 %) | 0.99 | `Project76Profile.exe+8015010` |  |
| [[fLimbMinDamageReduction]] | Dégâts à un membre : réduction minimum dès qu'il y a de la résistance (0,01 = 1 %) | 0.01 | `Project76Profile.exe+8014FF0` |  |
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
| `fPhysicalArmorBase` | Dégâts physiques contre la résistance : résistance fixe ajoutée pour tous | 0 | `Project76Profile.exe+8013E90` |  |
| `fPhysicalArmorBase_NORM` | Dégâts physiques, calcul « normalisé » (coupé par défaut) : résistance fixe ajoutée pour tous | 51 | `Project76Profile.exe+8014490` |  |
| `fPhysicalArmorDmgReductionExp` | Dégâts physiques contre la résistance : puissance du calcul dégâts ÷ résistance | 0.365 | `Project76Profile.exe+8013EB0` |  |
| `fPhysicalArmorDmgReductionExp_NORM` | Dégâts physiques, calcul « normalisé » (coupé par défaut) : puissance appliquée à la résistance | 0.6377 | `Project76Profile.exe+80144B0` |  |
| `fPhysicalArmorFactor` | Dégâts physiques contre la résistance : importance de la résistance (plus grand = mieux protégé) | 1 | `Project76Profile.exe+8013E70` |  |
| `fPhysicalArmorFactor_NORM` | Dégâts physiques, calcul « normalisé » (coupé par défaut) : importance de la résistance | 1 | `Project76Profile.exe+8014470` |  |
| `fPhysicalDamageBase` | Dégâts physiques contre la résistance : valeur fixe ajoutée aux dégâts | 0 | `Project76Profile.exe+8013E50` |  |
| `fPhysicalDamageFactor` | Dégâts physiques contre la résistance : importance des dégâts (plus grand = la résistance protège moins) | 0.15 | `Project76Profile.exe+8013E30` |  |
| `fPhysicalMaxDamageReduction` | Dégâts physiques contre la résistance : réduction maximum (0,99 = 99 %) | 0.99 | `Project76Profile.exe+8013ED0` |  |
| `fPhysicalMaxDamageReduction_NORM` | Dégâts physiques, calcul « normalisé » (coupé par défaut) : réduction maximum | 0.8 | `Project76Profile.exe+80144D0` |  |
| `fPhysicalMinDamageReduction` | Dégâts physiques contre la résistance : réduction minimum (0,01 = 1 %) | 0.01 | `Project76Profile.exe+8013EF0` |  |
| `fPhysicalMinDamageReduction_NORM` | Dégâts physiques, calcul « normalisé » (coupé par défaut) : réduction minimum | 0.01 | `Project76Profile.exe+80144F0` |  |
| [[fPhysicsDamage1Damage]] | Objet lancé : dégâts de base d'un petit objet | 1 | `Project76Profile.exe+8011D90` |  |
| `fPhysicsDamage1Mass` | Objet lancé : poids minimum pour faire des dégâts (petit objet) | 20 | `Project76Profile.exe+8011D30` |  |
| [[fPhysicsDamage2Damage]] | Objet lancé : dégâts de base d'un objet moyen | 5 | `Project76Profile.exe+8011DB0` |  |
| `fPhysicsDamage2Mass` | Objet lancé : poids à partir duquel il compte comme moyen | 50 | `Project76Profile.exe+8011D50` |  |
| [[fPhysicsDamage3Damage]] | Objet lancé : dégâts de base d'un objet lourd | 100 | `Project76Profile.exe+8011DD0` |  |
| `fPhysicsDamage3Mass` | Objet lancé : poids à partir duquel il compte comme lourd | 100 | `Project76Profile.exe+8011D70` |  |
| [[fPhysicsDamageSpeedBase]] | Objet lancé : multiplicateur de dégâts de départ, avant l'effet de la vitesse | 1 | `Project76Profile.exe+8011DF0` |  |
| [[fPhysicsDamageSpeedMin]] | Objet lancé : vitesse à dépasser pour faire des dégâts | 500 | `Project76Profile.exe+8011E30` |  |
| [[fPhysicsDamageSpeedMult]] | Objet lancé : hausse des dégâts selon la vitesse | 0.0001 | `Project76Profile.exe+8011E10` |  |
| `fPlayerBaseReviveHealth` | Joueur, réanimation : la vie de base | 1 | `Project76Profile.exe+80257A0` | Peut-être |
| [[fPlayerHealthHeartbeatFast]] | Joueur : rythme rapide de la vie | 0.1 | `Project76Profile.exe+8017110` |  |
| [[fPlayerHealthHeartbeatSlow]] | Joueur : rythme lent de la vie | 0.2 | `Project76Profile.exe+80170F0` |  |
| `fPlayerHealthSaveOnPauseLimit:GamePlay` | Jeu, joueur, vie : limite des sauvegardes sur pause | 0.25 | `Project76Profile.exe+805DD08` |  |
| `fPlayerLowHealthSnapshotFadeInTime` | Joueur, vie basse, états envoyés par le réseau : durée d'apparition progressive | 0.5 | `Project76Profile.exe+8018910` |  |
| [[fPlayerLowHealthSnapshotFadeOutTime]] | Joueur, vie basse, états envoyés par le réseau : durée de disparition progressive | 8 | `Project76Profile.exe+8018950` |  |
| `fPlayerMaxBlockResistance` | Part maximum des dégâts qu'un blocage peut arrêter, en % | 100 | `Project76Profile.exe+8019010` |  |
| `fPlayerMobilityBothLegsCrippledSpeedMult` | Joueur, déplacement, deux, « Legs », membres blessés : multiplicateur de vitesse | 0.4 | `Project76Profile.exe+7FFDA48` |  |
| `fPlayerMobilityOneLegCrippledSpeedMult` | Joueur, déplacement, membres seuls, membres blessés : multiplicateur de vitesse | 0.5 | `Project76Profile.exe+7FFDA28` |  |
| `fPoisonArmorBase` | Dégâts de poison contre la résistance : résistance fixe ajoutée pour tous | 0 | `Project76Profile.exe+80143D0` |  |
| `fPoisonArmorBase_NORM` | Dégâts de poison, calcul « normalisé » (coupé par défaut) : résistance fixe ajoutée pour tous | 51 | `Project76Profile.exe+8014850` |  |
| `fPoisonArmorDmgReductionExp` | Dégâts de poison contre la résistance : puissance du calcul dégâts ÷ résistance | 0.365 | `Project76Profile.exe+80143F0` |  |
| `fPoisonArmorDmgReductionExp_NORM` | Dégâts de poison, calcul « normalisé » (coupé par défaut) : puissance appliquée à la résistance | 0.6377 | `Project76Profile.exe+8014870` |  |
| `fPoisonArmorFactor` | Dégâts de poison contre la résistance : importance de la résistance (plus grand = mieux protégé) | 1 | `Project76Profile.exe+80143B0` |  |
| `fPoisonArmorFactor_NORM` | Dégâts de poison, calcul « normalisé » (coupé par défaut) : importance de la résistance | 1 | `Project76Profile.exe+8014830` |  |
