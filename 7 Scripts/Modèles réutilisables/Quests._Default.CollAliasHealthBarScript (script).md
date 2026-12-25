---
type: "script"
role: "Affiche la vie du premier du groupe en barre de progression"
categorie: "Modèles réutilisables"
code: "Oui"
aliases: ["Quests:_Default:CollAliasHealthBarScript (script)"]
---
# Quests:\_Default:CollAliasHealthBarScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Affiche la vie du premier du groupe en barre de progression

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : [[Principle of Parsimony]]
- Nom interne : `POP_Zachariadis` (numéro `00634E79`)
- Fichier : `papyrus/quests/_default/collaliashealthbarscript.psc`

> Displays an objective progress bar based on the health of the FIRST ref in this alias (works for actors or destructible objects). Only displays the health of the FIRST ref. Mainly for use with EWS which only adds actors (including bosses) to collection aliases. Collection alias version of DefaultAliasProgressBarScript. Note: if EXTEND this script, you can override the following functions: function CustomOnDestroyed(Player akPlayer) function CustomOnRepaired(Player akPlayer)
