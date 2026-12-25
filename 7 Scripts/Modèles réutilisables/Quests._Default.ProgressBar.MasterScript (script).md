---
type: "script"
role: "Gère la barre de progression de la quête"
categorie: "Modèles réutilisables"
code: "Non"
aliases: ["Quests:_Default:ProgressBar:MasterScript (script)"]
---
# Quests:\_Default:ProgressBar:MasterScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Gère la barre de progression de la quête

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : [[Event. Grahm's Meat-Cook|Event: Grahm's Meat-Cook]]
- Nom interne : `E02A_Meat_BBQ` (numéro `0054B3FA`)
- Fichier : `papyrus/quests/_default/progressbar/masterscript.psc`

> Manages an overall quest progress bar. PUBLIC FUNCTIONS: \* GetProgress() - Return current percentage of the progress bar \* ModProgress(float percentage) - Modify the progress bar by the specified percentage amount (negative values decrement) \* SetProgress(float percentage) - Set the progress bar to a specific percentage amount \* ModChangeRate(float rate) - Modify the natural change rate by the specified percentage/second value \* SetChangeRate(float rate) - Set the natural change rate to a new percentage/second value \* DisplayProgressBar() - Manually display the progress bar and begin decrement
