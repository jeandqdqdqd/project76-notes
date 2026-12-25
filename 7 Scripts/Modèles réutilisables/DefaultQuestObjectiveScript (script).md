---
type: "script"
role: "Gère les minuteurs des objectifs"
categorie: "Modèles réutilisables"
code: "Non"
---
# DefaultQuestObjectiveScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Gère les minuteurs des objectifs

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : [[Event. Monster Mash|Event: Monster Mash]]
- Nom interne : `CB02_MonsterMash` (numéro `0002443A`)
- Fichier : `papyrus/defaultquestobjectivescript.psc`

> Handles Quest Objective Timers Optional functions: StartObjective(int Objective) - do on start things (including starting an optional timer) EndObjective(int Objective) - do on end things (including stopping a running Objective Timer) Note: if you want to call these for non-timer objectives, MAKE SURE the \*TimeLimit\* data on this script for the objective is set to -1.0 (default)
