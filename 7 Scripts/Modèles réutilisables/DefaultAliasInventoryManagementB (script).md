---
type: "script"
role: "Valide des objectifs selon ce que contient l'inventaire"
categorie: "Modèles réutilisables"
code: "Non"
---
# DefaultAliasInventoryManagementB (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Valide des objectifs selon ce que contient l'inventaire

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : [[Early Warnings]]
- Nom interne : `FS01_MQ_Warn` (numéro `00002315`)
- Fichier : `papyrus/defaultaliasinventorymanagementb.psc`

> Manages completing/uncompleting objectives based on inventory contents Functions to call: RemoveRequiredItems() - removes items from this alias's container, often when completing the quest you will call this, especiall if this script is attached to a player alias. SetRequiredAmount(int amount) - overrides RequiredAmount property. SetRequiredItems(form\[\] requiredItems) - overrides the RequiredItems property. TransferRequiredItemsFromPlayerToThisContainer(Player PlayerToTakeItemsFrom) - will remove items from player, and put them into this container (ie to trigger objective updates, etc.) Used i
