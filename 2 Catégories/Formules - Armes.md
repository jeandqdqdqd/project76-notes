---
type: "catégorie"
elements: 12
---
# Formules - Armes

Système : [[Combat et armes]]

12 éléments.

- [[Portée de mêlée]] : Distance maximum d'un coup, en unités du jeu. fCombatDistance est lu par sub\_1415780B0, que cette fonction appelle.
- [[Portée d'un coup de crosse]] : L'allonge de l'arme ne compte pas ici.
- [[Coût d'une attaque puissante en PA]] : PA dépensés hors VATS.
- [[Bonus de Force en mêlée]] : Part de dégâts ajoutée : 0,5 = +50 %.
- [[Précision affichée]] : Note de précision : dispersion, recul et zoom, chacun avec son importance.
- [[Multiplicateur de compétence du joueur]] : Multiplie les dégâts selon la compétence de l'arme.
- [[Multiplicateur de compétence d'un PNJ]] : Même calcul pour les PNJ.
- [[Puissance d'un arc]] : Puissance de 0 à 1 selon le temps où l'arc est tendu. Avant fArrowBowMinTime, c'est fArrowMinPower.
- [[Vitesse d'une flèche]] : Part de la vitesse maximum.
- [[Gravité d'une flèche]] : Un tir faible retombe plus vite.
- [[Tremblement d'une flèche]] : Amplitude du tremblement. Le jeu la multiplie par sinus(Temps ÷ fArrowWobblePeriod × 2π).
- [[Rayon d'une mine en extérieur]] : Appliqué hors des cellules intérieures.
