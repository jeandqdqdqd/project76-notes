---
type: "script"
role: "Valide des objectifs selon ce que contient l'inventaire"
categorie: "Quêtes Wastelanders"
code: "Non"
---
# W05\_Inventory\_ScriptK (script)

Système : [[Quêtes et dialogues]] · Catégorie : [[Scripts - Quêtes Wastelanders]]

Valide des objectifs selon ce que contient l'inventaire

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : [[Treasure Unknown]]
- Nom interne : `W05_MQ_000P` (numéro `005698E4`)
- Fichier : `papyrus/w05_inventory_scriptk.psc`

> Manages completing/uncompleting objectives based on inventory contents Functions to call: RemoveRequiredItems() - removes items from this alias's container, often when completing the quest you will call this, especiall if this script is attached to a player alias. SetRequiredAmount(int amount) - overrides RequiredAmount property. SetRequiredItems(form\[\] requiredItems) - overrides the RequiredItems property. TransferRequiredItemsFromPlayerToThisContainer(Player PlayerToTakeItemsFrom) - will remove items from player, and put them into this container (ie to trigger objective updates, etc.) Used i
