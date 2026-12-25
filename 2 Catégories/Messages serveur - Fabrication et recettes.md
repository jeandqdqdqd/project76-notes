---
type: "catégorie"
elements: 8
---
# Messages serveur - Fabrication et recettes

Système : [[Inventaire et objets]]

8 éléments.

- [[WorkbenchNet.RequestCreateConstructibleObjectMessage|WorkbenchNet::RequestCreateConstructibleObjectMessage]] : Demande à fabriquer ou réparer un objet (Joueur → serveur)
- [[WorkbenchNet.CreateConstructibleObjectResponseMessage|WorkbenchNet::CreateConstructibleObjectResponseMessage]] : Dit si la fabrication a réussi (Serveur → joueur)
- [[WorkbenchNet.RequestRenameItemMsg|WorkbenchNet::RequestRenameItemMsg]] : Demande à renommer un objet (Joueur → serveur)
- [[WorkbenchNet.CreateRenameResponseMsg|WorkbenchNet::CreateRenameResponseMsg]] : Dit si l'objet a été renommé (Serveur → joueur)
- [[WorkbenchNet.RequestScrapItemMessage|WorkbenchNet::RequestScrapItemMessage]] : Demande à recycler un objet à l'établi (Joueur → serveur)
- [[WorkbenchNet.RequestScrapItemBatchMessage|WorkbenchNet::RequestScrapItemBatchMessage]] : Demande à recycler plusieurs objets à l'établi (Joueur → serveur)
- [[SyncAllRecipesMessage]] : Envoie toutes les recettes connues (Serveur → joueur)
- [[SyncLearnedRecipesMsg]] : Prévient qu'une recette est apprise (Serveur → joueur)
