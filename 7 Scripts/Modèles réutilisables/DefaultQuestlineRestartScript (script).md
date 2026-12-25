---
type: "script"
role: "Relance une série de quêtes au bon endroit"
categorie: "Modèles réutilisables"
code: "Non"
---
# DefaultQuestlineRestartScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Relance une série de quêtes au bon endroit

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : MTRZ01\_Lost Questline Restart Quest
- Nom interne : `MTRZ01_QuestlineRestart` (numéro `0016D52D`)
- Fichier : `papyrus/defaultquestlinerestartscript.psc`

> This script will loop through its "QuestRestartData", end to begining, checking the "RequiredQuest" field. This script will then start that entry's "KeywordToStart" or "QuestToStart" of the first entry it finds that's been completed. If no completed quests are found and "UseFallbackQuest" is true, it will automatically start the specified index (the first item in the list by default)
