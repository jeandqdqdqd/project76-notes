---
type: "script"
role: "Valide des objectifs selon ce que contient l'inventaire"
categorie: "Modèles réutilisables"
code: "Oui"
---
# DefaultAliasInventoryManagement (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Valide des objectifs selon ce que contient l'inventaire

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : [[Early Warnings]]
- Nom interne : `FS01_MQ_Warn` (numéro `00002315`)
- Fichier : `papyrus/defaultaliasinventorymanagement.psc`

> Manages completing/uncompleting objectives based on inventory contents Functions to call: Function RemoveRequiredItems(bool OnlyIfHasAllItems = true, bool StopManagingInventory = true) --- removes items from this alias's container, often when completing the quest you will call this, especially if this script is attached to a player alias. --- if OnlyIfHasAllItems = true (default) it will only remove items if ALL the required items are present --- If StopManagingInventory = true (default) it will also turn off further inventory management. TransferRequiredItemsFromPlayerToThisContainer(Player P
