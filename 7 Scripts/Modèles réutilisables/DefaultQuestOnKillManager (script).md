---
type: "script"
role: "Compte les ennemis tués par les joueurs de la quête"
categorie: "Modèles réutilisables"
code: "Non"
---
# DefaultQuestOnKillManager (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Compte les ennemis tués par les joueurs de la quête

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : [[Flavors of Mayhem]]
- Nom interne : `MTNM01_Mayhem` (numéro `0009732E`)
- Fichier : `papyrus/defaultquestonkillmanager.psc`

> Handles watching for OnKill events from Active Players and setting stages and objectives, and text replacement variabes for objectives like "Kill Things (X/Y)" FUNCTIONS: To override property data or set at run time: SetVictimKeyword(keyword NewVictimKeyword) SetVictimFaction(Faction NewVictimFaction) SetWeaponKeyword(keyword NewWeaponKeyword) SetVictimsRequired(int NewVictimsRequiredAmount) To display objective other than when victims are killed: SetVictimKeyword(keyword NewVictimKeyword) - to override property or set at run time
