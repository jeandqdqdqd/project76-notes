---
type: "liste"
---
# Réglages - Armure et dégâts 02

Retour : [[Réglages - Armure et dégâts]]

| Nom | À quoi ça sert | Valeur | Adresse Cheat Engine | Serveur ? |
|---|---|---|---|---|
| `fPoisonDamageBase` | Dégâts de poison contre la résistance : valeur fixe ajoutée aux dégâts | 0 | `Project76Profile.exe+8014390` |  |
| `fPoisonDamageFactor` | Dégâts de poison contre la résistance : importance des dégâts (plus grand = la résistance protège moins) | 0.15 | `Project76Profile.exe+8014370` |  |
| `fPoisonMaxDamageReduction` | Dégâts de poison contre la résistance : réduction maximum (0,99 = 99 %) | 0.99 | `Project76Profile.exe+8014410` |  |
| `fPoisonMaxDamageReduction_NORM` | Dégâts de poison, calcul « normalisé » (coupé par défaut) : réduction maximum | 0.8 | `Project76Profile.exe+8014890` |  |
| `fPoisonMinDamageReduction` | Dégâts de poison contre la résistance : réduction minimum (0,01 = 1 %) | 0.01 | `Project76Profile.exe+8014430` |  |
| `fPoisonMinDamageReduction_NORM` | Dégâts de poison, calcul « normalisé » (coupé par défaut) : réduction minimum | 0.01 | `Project76Profile.exe+80148B0` |  |
| `fPowerArmorBeaconCooldownMs` | Armure assistée : temps de repos des repères, en millisecondes | 120 | `Project76Profile.exe+8019DB0` |  |
| `fPowerArmorBrokenWeight` | Armure assistée : poids d'usure et réparation | 1 | `Project76Profile.exe+8019EF0` |  |
| `fPowerArmorDamageOnDeathPenalty` | Armure assistée, dégâts : pénalité sur la mort | 0 | `Project76Profile.exe+8019DD0` | Peut-être |
| [[fPowerArmorLowBatterySoundThreshold]] | Armure assistée : charge sous laquelle le son « batterie faible » se lance | 25 | `Project76Profile.exe+8019EB0` |  |
| `fPowerArmorPowerDrainPerActionPoint` | Armure assistée, énergie : perte par les points d'action (PA) | 0.05 | `Project76Profile.exe+8019E10` |  |
| `fPowerArmorPowerDrainPerImpactLand` | Armure assistée, énergie, perte par impact : atterrissage | 0 | `Project76Profile.exe+8019E90` | Peut-être |
| `fPowerArmorPowerDrainPerJump` | Armure assistée, énergie : perte par saut | 0 | `Project76Profile.exe+8019E70` | Peut-être |
| `fPowerArmorPowerDrainPerMeleeAttack` | Armure assistée, énergie, perte par au corps à corps : attaque | 0 | `Project76Profile.exe+8019E50` | Peut-être |
| `fPowerArmorPowerDrainPerSecondRunning` | Armure assistée, énergie, perte, par seconde : course | 0.05 | `Project76Profile.exe+8019E30` | Peut-être |
| `fPowerArmorTransitionImmunityTime` | Armure assistée, transition : durée de « Immunity » | 10 | `Project76Profile.exe+8019ED0` | Peut-être |
| [[fPowerAttackActionPointsPenalty]] | Attaque puissante : multiplie tout le coût en PA | 5 | `Project76Profile.exe+8014D90` |  |
| [[fPowerAttackCoolDownTime]] | Temps d'attente enregistré pour l'attaque puissante du joueur (0 = aucun ; effet exact supposé) | 0 | `Project76Profile.exe+8010090` |  |
| `fPowerAttackDefaultBonus` | Bonus par défaut d'attaque puissante | 1 | `Project76Profile.exe+8010510` | Peut-être |
| `fPropModScaleArmouiHealth` | Modification d'armure, facteur : la vie | 1 | `Project76Profile.exe+7FE3C78` | Peut-être |
| `fPropModScaleWeapuiHealth` | Modification d'arme, facteur : la vie | 1 | `Project76Profile.exe+7FE4EC8` | Peut-être |
| `fPropModScaleWeapusAttackDamage` | Modification d'objet, facteur, armes : dégâts d'attaque | 1 | `Project76Profile.exe+7FE4E48` | Peut-être |
| [[fRadiationHealthCurve]] | Forme de la perte de vie due aux radiations : 1 = régulière, plus grand = plus forte dès le début | 1 | `Project76Profile.exe+7FFF398` |  |
| [[fRadiationHealthMin]] | Part de la vie maximum que les radiations ne peuvent pas retirer (0 = aucune) | 0 | `Project76Profile.exe+7FFF378` |  |
| `fRadsArmorBase` | Dégâts de radiations contre la résistance : résistance fixe ajoutée pour tous | 0 | `Project76Profile.exe+80142F0` |  |
| `fRadsArmorBase_NORM` | Dégâts de radiations, calcul « normalisé » (coupé par défaut) : résistance fixe ajoutée pour tous | 51 | `Project76Profile.exe+80147B0` |  |
| `fRadsArmorDmgReductionExp` | Dégâts de radiations contre la résistance : puissance du calcul dégâts ÷ résistance | 0.365 | `Project76Profile.exe+8014310` |  |
| `fRadsArmorDmgReductionExp_NORM` | Dégâts de radiations, calcul « normalisé » (coupé par défaut) : puissance appliquée à la résistance | 0.6377 | `Project76Profile.exe+80147D0` |  |
| `fRadsArmorFactor` | Dégâts de radiations contre la résistance : importance de la résistance (plus grand = mieux protégé) | 1 | `Project76Profile.exe+80142D0` |  |
| `fRadsArmorFactor_NORM` | Dégâts de radiations, calcul « normalisé » (coupé par défaut) : importance de la résistance | 1 | `Project76Profile.exe+8014790` |  |
| `fRadsDamageBase` | Dégâts de radiations contre la résistance : valeur fixe ajoutée aux dégâts | 0 | `Project76Profile.exe+80142B0` |  |
| `fRadsDamageFactor` | Dégâts de radiations contre la résistance : importance des dégâts (plus grand = la résistance protège moins) | 0.15 | `Project76Profile.exe+8014290` |  |
| `fRadsMaxDamageReduction` | Dégâts de radiations contre la résistance : réduction maximum (0,99 = 99 %) | 0.99 | `Project76Profile.exe+8014330` |  |
| `fRadsMaxDamageReduction_NORM` | Dégâts de radiations, calcul « normalisé » (coupé par défaut) : réduction maximum | 0.8 | `Project76Profile.exe+80147F0` |  |
| `fRadsMinDamageReduction` | Dégâts de radiations contre la résistance : réduction minimum (0,01 = 1 %) | 0.01 | `Project76Profile.exe+8014350` |  |
| `fRadsMinDamageReduction_NORM` | Dégâts de radiations, calcul « normalisé » (coupé par défaut) : réduction minimum | 0.01 | `Project76Profile.exe+8014810` |  |
| [[fReEquipArmorTime]] | « Re », équipement : durée d'armure | 1 | `Project76Profile.exe+7FFDAA8` |  |
| `fRockitDamageBonusWeightMin` | Rockit Launcher, dégâts : poids minimum de bonus | 0 | `Project76Profile.exe+8011630` | Peut-être |
| `fRockitDamageBonusWeightMult` | Rockit Launcher, dégâts, bonus : multiplicateur de poids | 0 | `Project76Profile.exe+8011610` | Peut-être |
| `fShockArmorBase` | Dégâts électriques contre la résistance : résistance fixe ajoutée pour tous | 0 | `Project76Profile.exe+8014210` |  |
| `fShockArmorBase_NORM` | Dégâts électriques, calcul « normalisé » (coupé par défaut) : résistance fixe ajoutée pour tous | 51 | `Project76Profile.exe+8014710` |  |
| `fShockArmorDmgReductionExp` | Dégâts électriques contre la résistance : puissance du calcul dégâts ÷ résistance | 0.365 | `Project76Profile.exe+8014230` |  |
| `fShockArmorDmgReductionExp_NORM` | Dégâts électriques, calcul « normalisé » (coupé par défaut) : puissance appliquée à la résistance | 0.6848 | `Project76Profile.exe+8014730` |  |
| `fShockArmorFactor` | Dégâts électriques contre la résistance : importance de la résistance (plus grand = mieux protégé) | 1 | `Project76Profile.exe+80141F0` |  |
| `fShockArmorFactor_NORM` | Dégâts électriques, calcul « normalisé » (coupé par défaut) : importance de la résistance | 1 | `Project76Profile.exe+80146F0` |  |
| `fShockDamageBase` | Dégâts électriques contre la résistance : valeur fixe ajoutée aux dégâts | 0 | `Project76Profile.exe+80141D0` |  |
| `fShockDamageFactor` | Dégâts électriques contre la résistance : importance des dégâts (plus grand = la résistance protège moins) | 0.15 | `Project76Profile.exe+80141B0` |  |
| `fShockMaxDamageReduction` | Dégâts électriques contre la résistance : réduction maximum (0,99 = 99 %) | 0.99 | `Project76Profile.exe+8014250` |  |
| `fShockMaxDamageReduction_NORM` | Dégâts électriques, calcul « normalisé » (coupé par défaut) : réduction maximum | 0.8 | `Project76Profile.exe+8014750` |  |
| `fShockMinDamageReduction` | Dégâts électriques contre la résistance : réduction minimum (0,01 = 1 %) | 0.01 | `Project76Profile.exe+8014270` |  |
| `fShockMinDamageReduction_NORM` | Dégâts électriques, calcul « normalisé » (coupé par défaut) : réduction minimum | 0.01 | `Project76Profile.exe+8014770` |  |
| `fStatsHealthLevelMult` | Statistiques, vie : multiplicateur de niveau | 0 | `Project76Profile.exe+8017EB0` | Peut-être |
| `fStatsHealthStartMult` | Statistiques, vie : multiplicateur de début | 0 | `Project76Profile.exe+8017E90` | Peut-être |
| `fSubsequentPowerAttackDelay` | « Subsequent » : délai d'attaque puissante | 2 | `Project76Profile.exe+805FCC0` | Peut-être |
| `fSubsequentPowerBashDelay` | « Subsequent », énergie : délai de coup de crosse | 2 | `Project76Profile.exe+805FD00` | Peut-être |
| `fXPDeathRewardHealthThreshold` | Expérience, mort, récompenses : seuil de la vie | 0.01 | `Project76Profile.exe+801B698` |  |
| `iAINPCRacePowerChance` | PNJ, race : chance d'énergie | 5 | `Project76Profile.exe+80118B0` | Peut-être |
| `iArmorBaseSkill` | Armure : les compétences de base | 50 | `Project76Profile.exe+80175D0` | Peut-être |
| `iArmorDamageBootsChance` | Armure, dégâts : chance des pièces d'armure | 10 | `Project76Profile.exe+8010BB0` | Peut-être |
| `iArmorDamageCuirassChance` | Armure, dégâts : chance des pièces d'armure | 25 | `Project76Profile.exe+8010B30` | Peut-être |
| `iArmorDamageGauntletsChance` | Armure, dégâts : chance des pièces d'armure | 10 | `Project76Profile.exe+8010B90` | Peut-être |
| `iArmorDamageGreavesChance` | Armure, dégâts : chance des pièces d'armure | 15 | `Project76Profile.exe+8010B50` | Peut-être |
| `iArmorDamageHelmChance` | Armure, dégâts : chance des pièces d'armure | 10 | `Project76Profile.exe+8010B70` | Peut-être |
| `iArmorDamageShieldChance` | Armure, dégâts : chance de la protection | 30 | `Project76Profile.exe+8010BD0` | Peut-être |
| `iEnemyHealthDisplayAngle` | Ennemis, vie : angle d'affichage | 90 | `Project76Profile.exe+80454D8` | Peut-être |
| `iEnemyHealthDisplayTimeMS` | Ennemis, vie : durée d'affichage, en millisecondes | 500 | `Project76Profile.exe+8011B90` |  |
| `iFallLegDamageChance` | Chute, membres : chance de dégâts | 50 | `Project76Profile.exe+8017AF0` |  |
| `iHUDEnemyHealthSkullIconLevelDifference` | Affichage en jeu, ennemis, vie, crâne, images d'interface : écart de niveau | 10 | `Project76Profile.exe+8020DE0` |  |
| `iMessCrippledLimbExplodeBonus` | Désordre, membres blessés : bonus des explosions | 25 | `Project76Profile.exe+8011ED0` |  |
| `iMessIntactLimbDismemberChance` | Désordre, membres intacte : chance de membre arraché | 15 | `Project76Profile.exe+8011E90` | Peut-être |
| `iMessIntactLimbExplodeBonus` | Désordre, membres intacte : bonus des explosions | 25 | `Project76Profile.exe+8011EB0` |  |
| `iMessTargetedLimbExplodeBonus` | Désordre, cible, membres : bonus des explosions | 0 | `Project76Profile.exe+8011EF0` |  |
| `iNPCBasePerLevelHealthMult` | PNJ, par niveau : multiplicateur de base de la vie | 4 | `Project76Profile.exe+80170B0` | Peut-être |
| [[iPartialCrippleAV]] | Membres blessés partiels : les statistiques | 30 | `Project76Profile.exe+80137B0` |  |
| `iPerkHeavyArmorJumpSum` | Atouts, armure lourde : somme de saut | 35 | `Project76Profile.exe+80178F0` | Peut-être |
| `iPerkHeavyArmorSinkSum` | Atouts, armure lourde : somme de « Sink » | 35 | `Project76Profile.exe+8017910` | Peut-être |
| `iPerkLightArmorMasterMinSum` | Atouts, armure légère : somme minimum de la difficulté | 5 | `Project76Profile.exe+8011A30` | Peut-être |
| `iPlayerHealthHeartbeatFadeMS` | Joueur, vie : atténuation de rythme, en millisecondes | 8000 | `Project76Profile.exe+8017130` |  |
