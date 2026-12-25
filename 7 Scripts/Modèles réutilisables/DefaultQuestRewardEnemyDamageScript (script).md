---
type: "script"
role: "Récompense les joueurs selon les dégâts faits aux ennemis"
categorie: "Modèles réutilisables"
code: "Non"
---
# DefaultQuestRewardEnemyDamageScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Récompense les joueurs selon les dégâts faits aux ennemis

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : [[Event. Scorched Earth|Event: Scorched Earth]]
- Nom interne : `CB15_ScorchedEarth` (numéro `003E271D`)
- Fichier : `papyrus/defaultquestrewardenemydamagescript.psc`

> puts players into reward ref collections based on damage done to enemies How to use this script: \* Create a stage to set when you are ready to reward participating players (e.g. when all enemies in a wave are dead) \* Create a rewardPlayers ref collection to hold participating players (for each reward check you need) \* Create a stage to hold the rewards - this is set after the rewardPlayers ref collection is filled with participating players \* Condition the rewards with GetIsAliasRef(rewardPlayers) to only reward players that participated in damaging the enemies When enemiesDeadStage is set, pl
