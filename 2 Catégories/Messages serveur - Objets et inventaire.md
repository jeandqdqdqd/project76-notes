---
type: "catégorie"
elements: 24
---
# Messages serveur - Objets et inventaire

Système : [[Inventaire et objets]]

24 éléments.

- [[RequestPickUpItemMsg]] : Demande à ramasser un objet (Joueur → serveur)
- [[RequestDropItemMsg]] : Demande à jeter un objet au sol (Joueur → serveur)
- [[RequestTransferItemMsg]] : Demande à déplacer un objet d'un conteneur à un autre (Joueur → serveur)
- [[RequestTransferItemBatchMsg]] : Demande à déplacer plusieurs objets d'un coup (Joueur → serveur)
- [[RequestTransferItemResultMsg]] : Dit si le déplacement de l'objet a réussi (Serveur → joueur)
- [[CommitPendingDropsAndTransfersMsg]] : Valide les objets jetés ou déplacés qui étaient en attente (Joueur → serveur)
- [[RequestInventorySyncMsg]] : Demande l'inventaire à jour d'un conteneur (Joueur → serveur)
- [[RequestGrantItem]] : Demande à recevoir un objet, avec une quantité (Joueur → serveur)
- [[RequestUseUtilityItemMsg]] : Demande à utiliser un objet utilitaire sur une cible (Joueur → serveur)
- [[ReadBookEventMessage]] : Prévient qu'un livre ou une note a été lu (Joueur → serveur)
- [[SyncBooksReadMessage]] : Envoie la liste des livres déjà lus (Serveur → joueur)
- [[SeenLootMsg]] : Prévient que le joueur a vu un butin (Joueur → serveur)
- [[ContainerInteractionMsg]] : Gère l'ouverture d'un conteneur ou d'un vendeur (Les deux sens)
- [[HUDItemUpdateEventMsg]] : Affiche un objet gagné ou perdu à l'écran (Serveur → joueur)
- [[ShowItemRemovedFromStashMsg]] : Prévient qu'un objet a été retiré de la réserve (Serveur → joueur)
- [[UpdateDispenserRefMsg]] : Met à jour un distributeur d'objets (Serveur → joueur)
- [[PlayerStorageContainer.ScrapItemToStorageContainerMsg|PlayerStorageContainer::ScrapItemToStorageContainerMsg]] : Demande à recycler un objet et à ranger les composants dans la réserve (Joueur → serveur)
- [[PlayerStorageContainer.TransferAllItemsToStorageContainerMsg|PlayerStorageContainer::TransferAllItemsToStorageContainerMsg]] : Demande à ranger tous les objets possibles dans la réserve (Joueur → serveur)
- [[StashActivatorInteraction.RequestUnassignItem|StashActivatorInteraction::RequestUnassignItem]] : Demande à retirer un objet associé à un meuble de rangement (Joueur → serveur)
- [[RequestSetFavoriteItemsMsg]] : Enregistre les objets favoris et leurs raccourcis (Joueur → serveur)
- [[RequestClearFavoriteItemsMsg]] : Retire des objets des favoris (Joueur → serveur)
- [[RequestToggleTagForSearchMsg]] : Marque ou démarque un composant à rechercher (Joueur → serveur)
- [[SyncTaggedForSearchComponentsMsg]] : Envoie la liste des composants marqués (Serveur → joueur)
- [[BabylonBriefcasePickupMsg]] : Prévient qu'une mallette nucléaire a été ramassée (Nuclear Winter) (Serveur → joueur)
