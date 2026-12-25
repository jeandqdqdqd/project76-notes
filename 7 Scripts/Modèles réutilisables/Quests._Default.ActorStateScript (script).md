---
type: "script"
role: "Fait passer un personnage d'un état à un autre"
categorie: "Modèles réutilisables"
code: "Oui"
aliases: ["Quests:_Default:ActorStateScript (script)"]
---
# Quests:\_Default:ActorStateScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Fait passer un personnage d'un état à un autre

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `E01C_Tales_Dark_FlatwoodsMonster` (numéro `00548B55`)
- Fichier : `papyrus/quests/_default/actorstatescript.psc`

> Handles cycling between different actor states (e.g. invulnerability) for a boss fight. Currently supports 4 states. Any additional states will be ignored. PUBLIC FUNCTIONS: \* GoToActorState(int index) - Goes to the specified actor state and applies all relevant effects.

## Fonctions du moteur appelées

[[actor.SetBloodImpactMaterial|SetBloodImpactMaterial]]
