---
type: "catégorie"
elements: 58
---
# Fonctions Papyrus - Lieux et cellules

Système : [[Monde et lieux]]

58 éléments.

- [[location.AddKeyword]] : Ajoute un mot-clé au lieu
- [[location.AddLinkedLocation]] : Relie ce lieu à un autre
- [[objectreference.ClearFromOldLocations]] : Oublie les anciens lieux de l'objet
- [[location.CountActors]] : Compte les personnages du lieu
- [[cell.EnableFastTravel]] : Autorise ou non le voyage rapide depuis la cellule
- [[cell.GetActorOwner]] : Donne le personnage propriétaire de la cellule
- [[location.GetActors]] : Donne les personnages du lieu
- [[location.GetAllLinkedLocations]] : Donne les lieux reliés
- [[game.GetAllLocations]] : Donne tous les lieux du jeu
- [[objectreference.GetCurrentLocation]] : Donne le lieu où il se trouve
- [[objectreference.GetEditorLocation]] : Donne le lieu où il était placé au départ
- [[objectreference.GetEncounterZone]] : Donne sa zone de rencontre (niveau des ennemis)
- [[cell.GetFactionOwner]] : Donne la faction propriétaire de la cellule
- [[location.GetKeywordData]] : Lit la valeur attachée à un mot-clé du lieu
- [[objectreference.GetLocRefTypes]] : Donne ses types dans le lieu (boss, etc.)
- [[game.GetMatchingLocations]] : Trouve les lieux qui ont certains mots-clés et types
- [[location.GetMaxLevel]] : Donne le niveau maximum du lieu
- [[location.GetMinLevel]] : Donne le niveau minimum du lieu
- [[objectreference.GetParentCell]] : Donne la cellule où il se trouve
- [[location.GetParentLocations]] : Donne les lieux parents
- [[objectreference.GetParentRegion]] : Donne la région où il se trouve
- [[location.GetRefTypeAliveCount]] : Compte les vivants d'un type (boss, etc.)
- [[location.GetRefTypeDeadCount]] : Compte les morts d'un type (boss, etc.)
- [[objectreference.GetTransitionCell]] : Donne la cellule de transition
- [[objectreference.GetWorldSpace]] : Donne la carte (worldspace) où il se trouve
- [[cell.GetWorldXY]] : Donne la position X et Y de la cellule sur la carte
- [[location.HasCommonParent]] : Dit si deux lieux ont un parent commun
- [[location.HasEverBeenCleared]] : Dit si le lieu a déjà été nettoyé une fois
- [[objectreference.HasLocRefType]] : Dit s'il a ce type dans le lieu
- [[location.HasRefType]] : Dit si le lieu contient ce type de référence
- [[cell.IsAttached]] : Dit si la cellule est active autour du joueur
- [[location.IsChild]] : Dit si le lieu est dans un autre
- [[location.IsCleared]] : Dit si le lieu est nettoyé
- [[objectreference.IsInNukeZone]] : Dit s'il est dans une zone de bombe nucléaire
- [[cell.IsInstanceable]] : Dit si la cellule peut avoir plusieurs copies privées
- [[cell.IsInstanced]] : Dit si la cellule est une copie privée
- [[cell.IsInstancedDerived]] : Dit si la cellule est une copie de celle indiquée
- [[cell.IsInterior]] : Dit si c'est un intérieur
- [[location.IsLinkedLocation]] : Dit si deux lieux sont reliés
- [[cell.IsLoaded]] : Dit si la cellule est chargée
- [[location.IsLoaded]] : Dit si le lieu est chargé
- [[objectreference.IsRefInTransitionCell]] : Dit si un objet est dans la cellule de transition
- [[location.RemoveKeyword]] : Enlève un mot-clé du lieu
- [[location.RemoveLinkedLocation]] : Enlève le lien avec un autre lieu
- [[location.Reset]] : Remet le lieu à zéro (ennemis, objets)
- [[cell.SetActorOwner]] : Change le personnage propriétaire
- [[location.SetCleared]] : Marque le lieu comme nettoyé ou non
- [[cell.SetFactionOwner]] : Change la faction propriétaire
- [[cell.SetFogColor]] : Change la couleur du brouillard
- [[cell.SetFogPlanes]] : Change les distances du brouillard
- [[cell.SetFogPower]] : Change l'intensité du brouillard
- [[location.SetKeywordData]] : Change la valeur attachée à un mot-clé du lieu
- [[objectreference.SetLocRefType]] : Change son type dans un lieu
- [[objectreference.SetPersistLoc]] : Change le lieu où il reste en mémoire
- [[cell.SetPublic]] : Rend la cellule publique ou privée
- [[objectreference.UsesCellBasedNetworkingOptimization]] : Dit s'il utilise l'optimisation réseau par cellule
- [[location.GetActorsInInstancedLocation]] : Donne les personnages du lieu, dans la copie d'une quête (**Absente**)
- [[location.GetAllPlayersInInstancedLocation]] : Donne les joueurs du lieu, dans la copie d'une quête (**Absente**)
