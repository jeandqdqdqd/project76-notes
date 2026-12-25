---
type: "catégorie"
elements: 5
---
# Messages serveur - Achats Atomic Shop

Système : [[Commerce et boutique]]

5 éléments.

- [[ValidateEntitlementsMsg]] : Vérifie que la liste des achats est la même des deux côtés (Serveur → joueur)
- [[ValidateEntitlementsHashMismatchMsg]] : Renvoie la liste des achats quand elle est différente (Joueur → serveur)
- [[UpdateEntitlementRequests]] : Met à jour les achats du joueur (Les deux sens)
- [[RefreshEntitlementMappingsMsg]] : Recharge le lien entre les achats et les objets du jeu (Les deux sens)
- [[EntitlementMappingsRefreshReceiptMsg]] : Dit si ce lien a été rechargé (Serveur → joueur)
