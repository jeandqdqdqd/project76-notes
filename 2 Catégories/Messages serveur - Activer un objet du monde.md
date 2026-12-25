---
type: "catégorie"
elements: 8
---
# Messages serveur - Activer un objet du monde

Système : [[Terminaux, portes et activation]]

8 éléments.

- [[RequestActivateRefMsg]] : Demande à activer un objet du monde (porte, bouton, conteneur…) (Joueur → serveur)
- [[RequestActivateRefResultMsg]] : Dit si l'objet a été activé (Serveur → joueur)
- [[EvaluatePlayerActivationMsg]] : Demande si le joueur peut activer un objet (Joueur → serveur)
- [[EvaluatePlayerActivationResultMsg]] : Dit si le joueur peut activer l'objet (Serveur → joueur)
- [[RequestExitFurnitureDirectOnServerMsg]] : Demande à quitter un meuble (chaise, lit…) (Joueur → serveur)
- [[RefrMovedMessage]] : Donne la nouvelle position d'un objet (Serveur → joueur)
- [[ClientSpecificCollisionChangeMsg]] : Active ou coupe la collision d'un objet pour ce joueur (Serveur → joueur)
- [[RequestTextReplacementDataMsg]] : Demande les textes à remplacer dans des noms d'objets (Joueur → serveur)
