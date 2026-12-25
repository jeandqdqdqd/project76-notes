---
type: "script"
role: "Valide des objectifs selon ce que contient l'inventaire"
categorie: "Modèles réutilisables"
code: "Non"
---
# DefaultAliasInventoryManagementF (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Valide des objectifs selon ce que contient l'inventaire

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : [[Daily. Thrill of the Grill|Daily: Thrill of the Grill]]
- Nom interne : `TW010` (numéro `0023C7F3`)
- Fichier : `papyrus/defaultaliasinventorymanagementf.psc`

> Manages completing/uncompleting objectives based on inventory contents Functions to call: RemoveRequiredItems() - removes items from this alias's container, often when completing the quest you will call this, especiall if this script is attached to a player alias. SetRequiredAmount(int amount) - overrides RequiredAmount property. SetRequiredItems(form\[\] requiredItems) - overrides the RequiredItems property. TransferRequiredItemsFromPlayerToThisContainer(Player PlayerToTakeItemsFrom) - will remove items from player, and put them into this container (ie to trigger objective updates, etc.) Used i
